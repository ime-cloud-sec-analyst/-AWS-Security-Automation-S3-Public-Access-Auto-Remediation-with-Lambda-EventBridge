# 🔐 AWS Security Automation: S3 Public Access Auto-Remediation with Lambda & EventBridge

## 📌 Project Overview
This project demonstrates a **fully automated cloud security remediation solution** designed to detect and respond to publicly exposed Amazon S3 buckets in real time.

Built using AWS-native services, the solution enforces **continuous compliance, automated response, and audit logging**, aligning with enterprise security standards such as **ISO 27001, NCSC principles, and CIS benchmarks**.

This lab was implemented end-to-end with hands-on configuration, testing, troubleshooting, and validation, reflecting a **real-world cloud security engineering workflow**.

---

## 🚨 Problem Statement
Misconfigured S3 buckets with public access are a **critical cloud security vulnerability**, often leading to:

- Data breaches  
- Regulatory non-compliance (GDPR, ISO 27001)  
- Unauthorised data exposure  

Manual detection and remediation are:
- Slow  
- Error-prone  
- Not scalable  

👉 This project solves that by implementing **automated detection and remediation**.

---

## 🎯 Objectives

- Detect publicly exposed S3 buckets automatically  
- Trigger remediation without human intervention  
- Enforce security policies consistently  
- Provide full audit visibility for compliance  

---

## 🏗️ Architecture Diagram

![S3 Auto Remediation](s3-auto-remediation-architecture.png)

---

## ⚙️ Architecture Components

### 🟢 Amazon S3
- Storage service used for simulation  
- Configured with intentional public exposure for testing  

---

### 🟠 AWS Config
- Continuously monitors S3 bucket configurations  
- Detects non-compliant resources (public access enabled)  
- Evaluates compliance using managed rules  

---

### ⚡ Amazon EventBridge
- Captures AWS Config compliance change events  
- Acts as the event-driven trigger mechanism  
- Routes events to the Lambda function  

---

### 🟧 AWS Lambda
- Core remediation engine  
- Automatically executes security fixes:

  - Enables **Block Public Access**
  - Updates **S3 bucket policy**
  - Removes unsafe configurations  

- Uses IAM role with least privilege permissions  

---

### 📊 Amazon CloudWatch Logs
- Captures Lambda execution logs  
- Provides audit trail for:
  - Security events  
  - Remediation actions  
  - System behaviour  

---

## 🔄 End-to-End Workflow

1. An S3 bucket is configured with public access  
2. AWS Config detects the misconfiguration  
3. A compliance change event is generated  
4. EventBridge captures and routes the event  
5. Lambda function is triggered automatically  
6. Lambda executes remediation:
   - Blocks public access  
   - Updates bucket policy  
7. CloudWatch logs the full execution  

👉 Result: **Security issue detected and resolved in real-time**

---

## 🛠️ Implementation (Detailed Execution)

### 🔹 Step 1: AWS Config Setup
- Enabled AWS Config service  
- Configured resource recording  
- Enabled S3 bucket monitoring  

---

### 🔹 Step 2: S3 Bucket Creation
- Created test bucket  
- Enabled public access (for simulation purposes)  

---

### 🔹 Step 3: Config Rule Deployment
- Used managed rule: `s3-bucket-public-read-prohibited` / similar  
- Enabled compliance evaluation  
- Configured trigger conditions  

---

### 🔹 Step 4: Lambda Development
- Wrote remediation logic using Python (boto3)  
- Implemented:
  - Block Public Access API calls  
  - Bucket policy enforcement  

- Attached IAM role with:
  - `s3:PutBucketPublicAccessBlock`  
  - `s3:PutBucketPolicy`  

---

### 🔹 Step 5: EventBridge Integration
- Created rule for Config compliance events  
- Linked rule to Lambda target  
- Verified event pattern matching  

---

### 🔹 Step 6: Testing & Validation
- Simulated attack scenario (public exposure)  
- Observed:
  - Detection by Config  
  - Trigger via EventBridge  
  - Automatic remediation via Lambda  
  - Logs in CloudWatch  

---

## 🔐 Security Controls Implemented

- ✅ Automated compliance enforcement  
- ✅ Event-driven incident response  
- ✅ Least privilege IAM access  
- ✅ Real-time remediation  
- ✅ Centralised logging and monitoring  

---

## 📊 Key Outcomes

✔ Eliminated manual remediation effort  
✔ Reduced exposure window to seconds  
✔ Improved compliance posture  
✔ Enabled scalable cloud security automation  
✔ Provided full auditability for governance  

---

## 🧠 Skills Demonstrated

- AWS Config (Compliance & Governance)  
- Event-driven architecture (EventBridge)  
- Serverless automation (Lambda)  
- Cloud security remediation strategies  
- IAM policy design (least privilege)  
- Observability and logging (CloudWatch)  

---

## 📁 Project Structure



---

## 🚀 Future Enhancements

- Integrate AWS Security Hub for centralised findings  
- Add SNS notifications for alerting  
- Extend to multi-account environments (AWS Organizations)  
- Implement Terraform for Infrastructure as Code  
- Add SIEM integration (Splunk / Sentinel)  

---

## 👤 Author

**Ime Ben**  
AWS Cloud Security Engineer | DevSecOps | Automation Specialist  

- 🔗 GitHub: https://github.com/ime-cloud-sec-analyst  
- 🎯 Focus: Cloud Security | Threat Detection | Automation | Compliance  

---

## 💬 Final Note

This lab reflects a **real-world cloud security engineering scenario**, demonstrating how modern organisations can move from **reactive security** to **automated, proactive defence using AWS-native services**.

Designed and implemented end-to-end as part of a hands-on cloud security portfolio.
