## 4. ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS AND AZURE
## Name:KANISHKA S
## Reg no:212225040169
## OBJECTIVE

To identify storage assets in AWS S3 and Microsoft Azure Blob Storage, identify possible vulnerabilities and threats, assess their likelihood and impact, calculate risk levels, and recommend suitable security measures.

## REQUIREMENTS

- AWS Account
- Microsoft Azure Account
- Web Browser
- Internet Connection

## CLOUD SERVICES USED

- AWS – Amazon S3
- Microsoft Azure – Azure Blob Storage

---

# PART A – AWS S3 STORAGE ASSESSMENT

### Step 1: Access Amazon S3

1. Log in to the AWS Management Console.
2. Search for **S3** in the search bar.
3. Select **Amazon S3**.

### Step 2: Examine S3 Bucket Details

1. Open the **Buckets** section.
2. Select the bucket created in the previous experiment.
3. Examine the bucket overview.
4. Record the bucket name, AWS region, and number of objects.

**Observed Details:**

- Bucket Name: `student-cloud-storage-001-k`
- AWS Region: `Asia Pacific(Sydney)ap-southeast-2`
- Number of Objects: `0`

<img width="1918" height="925" alt="Screenshot 2026-12-08 081009" src="https://github.com/user-attachments/assets/ca7aeef7-dd83-4de2-bf5e-f53e4982691f" />



### Step 3: Check Block Public Access

1. Open the selected S3 bucket.
2. Go to the **Permissions** tab.
3. Find the **Block public access** section.
4. Check whether all public access is blocked.

**Observed Configuration:**

- Block All Public Access: **ON**

<img width="1917" height="279" alt="image" src="https://github.com/user-attachments/assets/bb0c5832-2c09-4a0f-9744-1c2a8985e51c" />


### Step 4: Check Bucket Versioning

1. Open the **Properties** tab.
2. Find the **Bucket Versioning** section.
3. Check whether versioning is enabled or disabled.

**Observed Configuration:**

- Bucket Versioning: **Disabled**
  <img width="1918" height="326" alt="image" src="https://github.com/user-attachments/assets/d8807eac-9a14-4ef5-8db8-d88788cdaa39" />



### Step 5: Check Default Encryption

1. Open the **Properties** tab.
2. Find the **Default encryption** section.
3. Check the encryption method used by the bucket.

**Observed Configuration:**

- Encryption Type: **SSE-S3**
- Encryption Status: **Enabled**
- Key Management: **Amazon S3 managed keys**
<img width="1918" height="354" alt="image" src="https://github.com/user-attachments/assets/d0ae45da-bcf1-4aac-903d-457c02c40f2f" />


### Step 6: Check Bucket Policy

1. Open the **Permissions** tab.
2. Find the **Bucket policy** section.
3. Check whether a bucket policy is configured.

**Observed Configuration:**

- Bucket Policy: **No policy configured**

<img width="1863" height="812" alt="Screenshot 2026-12-08 081401" src="https://github.com/user-attachments/assets/1eadd71b-d75f-440a-905f-9066c763da87" />



### Step 7: Check Object Ownership and ACL

1. Open the **Permissions** tab.
2. Find the **Object Ownership** section.
3. Check the ownership setting and ACL status.

**Observed Configuration:**

- Object Ownership: **Bucket owner enforced**
- ACLs: **Disabled**
<img width="1892" height="227" alt="Screenshot 2026-12-08 081433" src="https://github.com/user-attachments/assets/bdc53050-784f-4ee9-9462-1eb70230f2b5" />



### Step 8: Check Server Access Logging

1. Open the **Properties** tab.
2. Find the **Server access logging** section.
3. Check whether logging is enabled or disabled.

**Observed Configuration:**

- Server Access Logging: **Disabled**

<img width="1890" height="192" alt="Screenshot 2026-12-08 081500" src="https://github.com/user-attachments/assets/edb82585-519e-4e8c-8d4b-6d0007fd6b3d" />



---

# PART B – AWS S3 RISK ASSESSMENT

Risk assessment is performed by identifying possible threats and calculating their risk scores.

### Risk Score Formula

**Risk Score = Likelihood × Impact**

### Likelihood Scale

| Likelihood | Score |
|---|---:|
| Very Low | 1 |
| Low | 2 |
| Medium | 3 |
| High | 4 |
| Very High | 5 |

### AWS S3 Risk Assessment Table

| Storage Asset | Identified Risk | Possible Threat | Likelihood | Impact | Risk Score | Risk Level |
|---|---|---|---:|---:|---:|---|
| S3 Bucket | Versioning disabled | Accidental or malicious data deletion | 3 | 4 | 12 | High |
| S3 Bucket | Access logging disabled | Difficult investigation of unauthorized activity | 3 | 3 | 9 | Medium |

### Risk Observation

1. Versioning is disabled, which may make data recovery difficult after accidental deletion or modification.
2. Server access logging is disabled, which may make it difficult to investigate suspicious activities.
3. Block Public Access is enabled, helping prevent unintended public access.
4. Default encryption using SSE-S3 is enabled.
5. Bucket owner enforced is enabled and ACLs are disabled.
6. No bucket policy is configured. This is not considered a vulnerability by itself.

---

# PART C – SECURITY RECOMMENDATIONS

1. Enable Block Public Access to prevent unintended public exposure.
2. Enable S3 Versioning to recover accidentally deleted or modified objects.
3. Enable appropriate logging to monitor bucket activity.
4. Apply least-privilege IAM permissions.
5. Use server-side encryption to protect stored data.
6. Regularly review bucket policies and access permissions.
7. Disable ACLs and use policy-based access control where appropriate.

---

# PART D – AZURE RISK ASSESSMENT

Prepare the following table using the **actual configuration observed**.

### Azure Risk Assessment Table

| Asset | Vulnerability | Threat | Likelihood | Impact | Risk Score | Risk Level |
|---|---|---|---:|---:|---:|---|
| Azure Blob Storage | Anonymous access enabled* | Unauthorized data access | 4 | 5 | 20 | Critical |
| Azure Storage | Data protection disabled* | Permanent data loss | 3 | 4 | 12 | High |
| Azure Storage | Excessive permissions* | Unauthorized modification | 3 | 4 | 12 | High |
| Azure Storage | Unrestricted network access* | External attack/access | 3 | 4 | 12 | High |

**Note:** The asterisk (*) indicates a possible vulnerability. Confirm the actual Azure configuration before including it as an observed risk.

The Azure storage configuration is assessed by identifying possible risks, their likelihood, and their impact.

**Risk Score = Likelihood × Impact**

---

# PART E – AZURE BLOB STORAGE RISK ASSESSMENT

### Risk Score Formula

**Risk Score = Likelihood × Impact**

### Azure Risk Assessment Table

| Storage Asset | Identified Risk | Possible Threat | Likelihood | Impact | Risk Score | Risk Level |
|---|---|---|---:|---:|---:|---|
| Azure Blob Storage | Anonymous access enabled* | Unauthorized data access | 4 | 5 | 20 | Critical |
| Azure Storage | Data protection disabled* | Permanent data loss | 3 | 4 | 12 | High |
| Azure Storage | Excessive permissions* | Unauthorized modification | 3 | 4 | 12 | High |
| Azure Storage | Unrestricted network access* | External attack or access | 3 | 4 | 12 | High |

**Note:** The asterisk (*) indicates a possible risk scenario, not a verified finding. Confirm the actual Azure settings before marking any risk as observed.

---

# PART F – AWS AND AZURE SECURITY COMPARISON

| Security Feature | AWS S3 | Azure Blob Storage |
|---|---|---|
| Public Access Control | Block Public Access | Anonymous Access Control |
| Encryption | SSE-S3 / SSE-KMS | Azure Storage Encryption |
| Versioning | S3 Versioning | Blob Versioning |
| Data Recovery | Versioning and other recovery controls | Soft Delete and Versioning |
| Access Control | IAM and Bucket Policies | RBAC and Access Policies |
| Logging and Monitoring | S3 Logging and Cloud Monitoring | Azure Monitoring and Logging |
| Network Security | Bucket and network controls | Storage Networking and Private Endpoints |

---

# RESULT

The storage assets in AWS S3 and Microsoft Azure Blob Storage were studied for their security configurations and possible vulnerabilities. Risks were identified based on their likelihood and impact, and risk scores were calculated using the formula **Risk Score = Likelihood × Impact**. Suitable security recommendations were provided to improve cloud storage security and protect stored data.
