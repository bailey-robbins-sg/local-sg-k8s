# Deploying Sourcegraph on AWS EKS with Kustomize

This guide provides step-by-step instructions for deploying Sourcegraph on Amazon EKS using Kustomize, based on real-world deployment experience.

## Prerequisites

- AWS CLI configured with appropriate permissions
- kubectl installed and configured
- eksctl installed
- helm installed
- Domain registered (optional, for HTTPS)

## Step 1: Create EKS Cluster

### 1.1 Create cluster with proper networking

**⚠️ Critical**: Create cluster with **public subnets** to avoid connectivity issues.

**⚠️ Important**: Do NOT enable **AWS Auto Mode** when creating the cluster, as it restricts manual nodegroup creation and add-on management.

**Via EKS Console:**
1. Go to EKS Console → Create cluster
2. **Auto mode**: Keep **DISABLED** (do not enable Auto mode)
3. **Networking**: Choose **public subnets** for worker nodes
4. **Endpoint access**: Choose "Public and private"
5. **Add-ons**: Include these essential add-ons:
   - CoreDNS
   - kube-proxy  
   - Amazon VPC CNI
   - EKS Pod Identity Agent
   - **Amazon EBS CSI Driver** (crucial for persistent storage)

**Via eksctl (alternative):**
```bash
eksctl create cluster \
  --name your-cluster-name \
  --region us-east-1 \
  --nodegroup-name standard-workers \
  --node-type m5.large \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 4 \
  --managed
```

### 1.2 Create Node Group (if not using eksctl auto-creation)

**⚠️ Required**: If you created the cluster via EKS Console without nodes, create a managed node group:

**Via EKS Console (Recommended for console-created clusters):**
1. Go to your cluster → Compute tab → Node groups
2. Click "Add node group"
3. Configure:
   - **Name**: standard-workers
   - **Instance types**: m5.large or similar
   - **Capacity type**: On-Demand
   - **Scaling configuration**: Desired: 2, Min: 1, Max: 4
   - **Subnets**: Select your public subnets

**Via eksctl (Only works for eksctl-managed clusters):**
```bash
# This only works if the cluster was originally created with eksctl
# For console-created clusters, use the console method above
eksctl create nodegroup \
  --cluster=your-cluster-name \
  --region=us-east-1 \
  --name=standard-workers \
  --node-type=m5.large \
  --nodes=2 \
  --nodes-min=1 \
  --nodes-max=4 \
  --managed
```

**Note**: Console-created clusters require VPC/subnet information that eksctl doesn't have access to. Use the EKS Console method for console-created clusters.

### 1.3 Configure kubectl
```bash
aws eks update-kubeconfig --region us-east-1 --name your-cluster-name
kubectl get nodes  # Verify connectivity
```

### 1.4 Tag subnets for ALB discovery

**⚠️ Important**: ALB controller requires specific subnet tags.

```bash
# Get cluster subnets
aws eks describe-cluster --name your-cluster-name --query 'cluster.resourcesVpcConfig.subnetIds'

# Tag public subnets for internet-facing ALBs
aws ec2 create-tags --resources <PUBLIC_SUBNET_ID_1> <PUBLIC_SUBNET_ID_2> --tags \
  Key=kubernetes.io/cluster/your-cluster-name,Value=shared \
  Key=kubernetes.io/role/elb,Value=1

# Tag private subnets for internal ALBs (if you have them)
aws ec2 create-tags --resources <PRIVATE_SUBNET_ID_1> <PRIVATE_SUBNET_ID_2> --tags \
  Key=kubernetes.io/cluster/your-cluster-name,Value=shared \
  Key=kubernetes.io/role/internal-elb,Value=1
```

## Step 2: Install AWS Load Balancer Controller

### 2.1 Create IAM role and service account
```bash
# Associate IAM OIDC provider with cluster (required for IRSA)
eksctl utils associate-iam-oidc-provider --region us-east-1 --cluster your-cluster-name --approve

# Download and create the IAM policy
curl -o iam_policy.json https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.13.4/docs/install/iam_policy.json
aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy --policy-document file://iam_policy.json

# Create service account with IAM role
eksctl create iamserviceaccount \
    --cluster=your-cluster-name \
    --namespace=kube-system \
    --name=aws-load-balancer-controller \
    --attach-policy-arn=arn:aws:iam::<ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
    --override-existing-serviceaccounts \
    --region us-east-1 \
    --approve
```

### 2.2 Install controller via Helm

**⚠️ First verify kubectl connectivity:**
```bash
# Update kubeconfig to point to your cluster
aws eks update-kubeconfig --region us-east-1 --name your-cluster-name

# Verify connectivity before proceeding
kubectl get nodes
```

```bash
# Add EKS chart repository
helm repo add eks https://aws.github.io/eks-charts
helm repo update

# Install controller with region and VPC ID specified
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=your-cluster-name \
  --set region=us-east-1 \
  --set vpcId=<YOUR_VPC_ID> \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

**Get VPC ID:**
```bash
aws eks describe-cluster --name your-cluster-name --query 'cluster.resourcesVpcConfig.vpcId' --output text
```

### 2.3 Verify controller is running
```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller
kubectl logs -n kube-system deployment/aws-load-balancer-controller
```

## Step 3: Configure Sourcegraph Deployment

### 3.1 Clone the repository
```bash
git clone https://github.com/sourcegraph/deploy-sourcegraph-k8s.git
cd deploy-sourcegraph-k8s
git checkout <latest-version>  # Check releases page for latest tag
```

### 3.2 Set up your instance configuration
```bash
# Copy template to your instance
cp -r instances/template instances/my-sourcegraph
cd instances/my-sourcegraph

# Rename template files
mv kustomization.template.yaml kustomization.yaml
mv buildConfig.template.yaml buildConfig.yaml
```

### 3.3 Configure kustomization.yaml

**Key components to enable:**

```yaml
# Storage class for AWS
- ../../components/storage-class/aws/ebs-csi

# ALB ingress
- ../../components/ingress/alb

# Instance size (choose appropriate size)
- ../../components/sizes/xs  # or s, m, l, xl based on needs

# Create namespace
- ../../components/resources/namespace
```

**⚠️ Warning**: Use `ebs-csi` storage class, not `aws-ebs` for modern EKS clusters.

### 3.4 Configure external access

**For HTTP only:**
Leave managed-cert commented out in kustomization.yaml.

**For HTTPS with custom domain:**

#### 3.4.1 Check existing certificate or create new one
```bash
# List existing certificates to check if you can reuse one
aws acm list-certificates --query 'CertificateSummaryList[*].[CertificateArn,DomainName,Status]' --output table

# If your domain matches an existing ISSUED certificate, note the ARN
# Otherwise, request a new certificate for your domain
aws acm request-certificate \
  --domain-name yourdomain.com \
  --validation-method DNS \
  --region us-east-1
```

#### 3.4.2 Validate certificate (if creating new)
```bash
# Get validation records for new certificate
aws acm describe-certificate --certificate-arn <NEW_CERT_ARN> --query 'Certificate.DomainValidationOptions[0].ResourceRecord'

# Add the CNAME record to Route 53 (replace with your values)
aws route53 change-resource-record-sets --hosted-zone-id <YOUR_HOSTED_ZONE_ID> --change-batch '{
  "Changes": [{
    "Action": "CREATE",
    "ResourceRecordSet": {
      "Name": "<VALIDATION_CNAME_NAME>",
      "Type": "CNAME",
      "TTL": 60,
      "ResourceRecords": [{"Value": "<VALIDATION_CNAME_VALUE>"}]
    }
  }]
}'

# Wait for certificate to become ISSUED
aws acm wait certificate-validated --certificate-arn <CERT_ARN>
```

#### 3.4.3 Configure Sourcegraph for HTTPS

**Edit buildConfig.yaml:**
1. Open `instances/my-sourcegraph/buildConfig.yaml` in a text editor
2. Add your certificate ARN (replace with your actual values):
   ```yaml
   AWS_MANAGED_CERT_ARN=arn:aws:acm:us-east-1:YOUR-ACCOUNT-ID:certificate/YOUR-CERT-ID
   ```

**Edit kustomization.yaml:**
1. Open `instances/my-sourcegraph/kustomization.yaml`
2. Uncomment the managed-cert component by removing the `#`:
   ```yaml
   - ../../components/ingress/managed-cert
   ```

#### 3.4.4 Create Route 53 DNS record

**Via Route 53 Console (Recommended):**
1. Go to Route 53 Console → Hosted zones
2. Select your domain's hosted zone
3. Click "Create record"
4. Configure:
   - **Record name**: Leave blank (for root domain) or enter subdomain
   - **Record type**: A
   - **Alias**: Toggle ON
   - **Route traffic to**: Alias to Application and Classic Load Balancer
   - **Region**: us-east-1 (or your region)
   - **Choose load balancer**: Select your ALB from the dropdown
5. Click "Create records"

**Via AWS CLI:**
```bash
# Get your ALB DNS name
ALB_DNS=$(kubectl get ingress sourcegraph-frontend -n ns-sourcegraph -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

# Get your Route 53 hosted zone ID
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name yourdomain.com --query 'HostedZones[0].Id' --output text | cut -d'/' -f3)

# Create A record pointing your domain to the ALB
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch '{
  "Changes": [{
    "Action": "UPSERT",
    "ResourceRecordSet": {
      "Name": "yourdomain.com",
      "Type": "A",
      "AliasTarget": {
        "DNSName": "'$ALB_DNS'",
        "EvaluateTargetHealth": false,
        "HostedZoneId": "Z35SXDOTRQ7X7K"
      }
    }
  }]
}'
```

**Note**: The HostedZoneId "Z35SXDOTRQ7X7K" is for ALBs in us-east-1. For other regions, check [AWS documentation](https://docs.aws.amazon.com/general/latest/gr/elb.html).

## Step 4: Deploy Sourcegraph

### 4.1 Generate and apply manifests
```bash
# Generate cluster manifests
kubectl kustomize instances/my-sourcegraph > cluster.yaml

# Review generated manifests
less cluster.yaml

# Apply to cluster
kubectl apply -f cluster.yaml
```

### 4.2 Add required ALB annotation

**⚠️ Critical**: The ALB needs the scheme annotation to create listeners.

```bash
# Add missing scheme annotation for internet-facing ALB
kubectl annotate ingress sourcegraph-frontend -n ns-sourcegraph \
  alb.ingress.kubernetes.io/scheme=internet-facing --overwrite
```

### 4.3 Configure RBAC permissions

**⚠️ Required**: Sourcegraph needs permissions to discover services.

```bash
# Grant view permissions to default service account
kubectl create rolebinding default-view \
  --clusterrole=view \
  --serviceaccount=ns-sourcegraph:default \
  -n ns-sourcegraph
```



## Step 5: Verify Deployment

### 5.1 Check pod status
```bash
kubectl get pods -n ns-sourcegraph
```

All pods should be in `Running` state.

### 5.2 Check storage
```bash
kubectl get pvc -n ns-sourcegraph
```

All PVCs should be `Bound`.

### 5.3 Check ingress
```bash
kubectl get ingress -n ns-sourcegraph
```

Should show an ADDRESS with your ALB DNS name.

### 5.4 Check ALB creation
```bash
aws elbv2 describe-load-balancers --query 'LoadBalancers[?Scheme==`internet-facing`].[LoadBalancerName,DNSName]' --output table
```

## Step 6: Access Sourcegraph

### 6.1 Get access URL
```bash
kubectl get ingress sourcegraph-frontend -n ns-sourcegraph -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

### 6.2 Access and configure
1. Open the URL in your browser
2. Complete initial site setup
3. Create admin user
4. Configure repositories and settings

## Common Issues and Solutions

### Issue: Pods stuck in Pending state
**Cause**: Storage class issues
**Solution**: Verify EBS CSI driver is installed and working:
```bash
kubectl get pods -n kube-system | grep ebs-csi
aws eks list-addons --cluster-name your-cluster-name
```

### Issue: ALB not created / Ingress has no ADDRESS
**Cause**: Missing ALB scheme annotation
**Solution**: Add the scheme annotation:
```bash
kubectl annotate ingress sourcegraph-frontend -n ns-sourcegraph \
  alb.ingress.kubernetes.io/scheme=internet-facing --overwrite
```

### Issue: Can't discover subnets
**Cause**: Subnets not properly tagged for ALB controller
**Solution**: Add required tags to your subnets (see Step 1.3)

### Issue: Sign-in doesn't persist / redirects back to login
**Cause**: Site configuration issue or incorrect ingress setup
**Solution**: Verify that your ingress has the correct hostname and SSL configuration, and check Sourcegraph's site configuration

### Issue: 401 errors in browser console
**Cause**: Missing RBAC permissions for service discovery
**Solution**: Create view rolebinding for default service account (see Step 4.3)

### Issue: SSL certificate errors
**Cause**: Certificate pending validation or wrong domain
**Solution**: 
1. Check certificate status: `aws acm describe-certificate --certificate-arn <ARN>`
2. Add DNS validation CNAME record to Route 53
3. Wait for certificate to show "ISSUED" status

## Security Considerations

1. **Use private subnets for production** with NAT Gateway or VPC endpoints
2. **Configure external authentication** providers for enterprise use
3. **Use HTTPS** with proper certificates for production deployments
4. **Regularly update** Sourcegraph and EKS add-ons

## Resources

- [Official Sourcegraph Kustomize Documentation](https://sourcegraph.com/docs/admin/deploy/kubernetes/kustomize)
- [EKS-specific Deployment Guide](https://sourcegraph.com/docs/admin/deploy/kubernetes/kustomize/eks)
- [AWS Load Balancer Controller Documentation](https://kubernetes-sigs.github.io/aws-load-balancer-controller/)

## Cleanup

To remove the deployment:
```bash
kubectl delete -f cluster.yaml
kubectl delete namespace ns-sourcegraph
helm uninstall aws-load-balancer-controller -n kube-system
eksctl delete cluster --name your-cluster-name --region us-east-1
```
