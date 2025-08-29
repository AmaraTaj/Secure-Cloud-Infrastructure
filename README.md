# Secure-Cloud-Infrastructure
 ✅ Deliverables
1. Audit IAM Policy
- Exported IAM policies before and after applying least privilege.
```bash
gcloud projects get-iam-policy secure-cloud-470009 --format=json > iam_policy.json
gcloud projects get-iam-policy secure-cloud-470009 --format=json > updated_iam_policy.json
Removed overly broad roles and applied least privilege access.

2. Apply IAM + Multi-Region Backups
Added role-based access using IAM bindings.

bash
Copy code
gcloud projects add-iam-policy-binding secure-cloud-470009 \
  --member="user:ammaraht43@gmail.com" \
  --role="roles/viewer"
Created a multi-region Cloud Storage bucket for secure backups:

bash
Copy code
gcloud storage buckets create gs://secure-backup-bucket-123 \
    --location=US \
    --default-storage-class=STANDARD
gcloud storage buckets update gs://secure-backup-bucket-123 --versioning
Uploaded test + security-related files:

bash
Copy code
gcloud storage cp iam_policy.json gs://secure-backup-bucket-123/

3. Web Application Firewall (WAF) / Alternative Security
⚠️ Cloud Armor API could not be enabled due to project-level restrictions.
As an alternative, VPC Firewall Rules were implemented to simulate WAF behavior.

Allow only HTTP (80) and HTTPS (443):

bash
Copy code
gcloud compute firewall-rules create allow-web \
  --direction=INGRESS \
  --priority=1000 \
  --network=default \
  --action=ALLOW \
  --rules=tcp:80,tcp:443 \
  --source-ranges=0.0.0.0/0
Deny all other ingress traffic:

bash
Copy code
gcloud compute firewall-rules create deny-all-ingress \
  --direction=INGRESS \
  --priority=2000 \
  --network=default \
  --action=DENY \
  --rules=all \
  --source-ranges=0.0.0.0/0
Verify firewall rules:

bash
Copy code
gcloud compute firewall-rules list --format="table(name,network,direction,priority,allowed,denied)"

📊 Summary
✅ Audited GCP IAM policies for compliance.
✅ Applied least privilege IAM.
✅ Configured multi-region backup bucket with versioning.
✅ Implemented firewall-based WAF alternative due to Cloud Armor unavailability.

🏷️ Tools Used
Google Cloud Platform (IAM, Storage, Firewall)
Cloud Shell (gcloud CLI)


