# 🚀 Secure File Transfer using AWS Transfer Family (SFTP)

## 📌 Project Overview

This project demonstrates the implementation of a secure file transfer system using AWS Transfer Family (SFTP) integrated with Amazon S3.

The system enables authenticated users to securely upload and download files using public-key authentication while following cloud security best practices.

---

## 🏗️ Architecture

Client (FileZilla)
        ↓
AWS Transfer Family (SFTP Server)
        ↓
IAM Role (S3 Permissions)
        ↓
Amazon S3 Bucket

---

## 🛠️ Services Used

- AWS Transfer Family (SFTP)
- Amazon S3
- AWS IAM
- FileZilla (Client Testing)
- PuTTYgen (Key Pair Generation)

---

## ⚙️ Implementation Steps

### 1. Create S3 Bucket
- Created an S3 bucket for file storage
- Configured bucket permissions:
  - ListBucket
  - GetObject
  - PutObject

### 2. Create IAM Role
- Trusted Entity: AWS Transfer Family
- Attached S3 access policy
- Implemented least privilege access

### 3. Create Transfer Family Server
- Protocol: SFTP
- Endpoint: Public
- Associated IAM role

### 4. Add SFTP User
- Username: raj
- Home directory mapped to specific S3 path
- Uploaded public key generated via PuTTYgen

### 5. Client Configuration
- Host: Transfer Server Endpoint
- Protocol: SFTP
- Username: raj
- Authentication: Private Key (.ppk file)

Tested successfully:
- File Upload
- File Download

---

## 🔐 Security Features

- Public Key Authentication
- IAM Role-based Access Control
- Restricted S3 Permissions
- Secure File Transfer Protocol (SFTP)
- Folder-level Access Restriction

---

## 📂 Example Folder Structure

s3://your-bucket-name/raj/

Users can access only their assigned directory.

---

## 🎯 Key Learnings

- Practical implementation of AWS Transfer Family
- Deep understanding of IAM Roles and Policies
- Secure authentication using SSH keys
- S3 access control configuration
- Designing secure file transfer architecture

---

## 🚀 Future Enhancements

- Enable Server-Side Encryption (SSE-S3 / SSE-KMS)
- Enable CloudWatch Logging
- Make bucket private with stricter policy
- Implement multi-user architecture
- Deploy infrastructure using Terraform or CloudFormation

---

## 👩‍💻 Author

Sakshi Gosavi  
Final Year Engineering Student  
Interested in Cloud & DevOps
