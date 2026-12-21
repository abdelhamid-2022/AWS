# 💾 EC2 + S3 Filesystem Architecture

## 📋 Overview

**Amazon S3 File System** is designed to allow **EC2 instances** to interact with **S3 objects** through a **file-system path**, providing seamless integration between compute and object storage.

- 🚀 **High-performance shared file system access** to S3 buckets
- 📂 **File and directory operations** through a standard filesystem interface
- 🔗 **Filesystem integration** for applications running on supported compute resources

<br?

# Test

---

## 📊 S3 File System Architecture

![EC2 S3 filesystem Architecture](./assets/EC2-S3_filesystem-Arch.png)

![S3 Files Overview](./assets/S3-Files.png)

---

## 🎯 Design Patterns: Storage Options

| Design Pattern       | Use Case                                                                                 |
|----------------------|------------------------------------------------------------------------------------------|
| **EC2 → S3**         | Store unstructured data files, backups, and documents; generally the **preferred option** |
| **EC2 → EBS**        | A real filesystem attached directly to the EC2 instance                                  |
| **EC2 → EFS**        | A shared filesystem accessible by multiple EC2 instances                                |
| **EC2 → S3 Files** | Access S3-backed data through a file-system interface          |

---

## 📝 Step-by-Step Implementation Guide

### 1️⃣ Create an S3 Bucket

![S3 Bucket Setup](./assets/S3-Bucket.png)

**Prerequisites for S3 File Systems:**
- ✅ **Subnet**: S3 File System uses **Mount Targets** within a VPC to provide network access from supported compute resources.
- ✅ **Bucket Versioning**: Must be **enabled**
- ✅ **Compatibility**: Can attach to EC2, Lambda, ECS

---

### 2️⃣ Create S3 File System & SG

#### Security Group Configuration for **Mount Target**
![S3 Filesystem Security Group](./assets/S3-filesystem-SG.png)

#### **S3 Filesystem** 
![S3 Filesystem Configuration](./assets/S3-Filesystem.png)

![S3 Filesystem Created](./assets/S3-Filesystem-Created.png)

**Key Configuration Points:**
- 🔐 Configure appropriate Security Groups
- 🌐 Select VPC and subnet where EC2 will reside
- 📦 Link to your S3 bucket with versioning enabled

---

### 3️⃣ Create IAM Role for EC2

![EC2 IAM Role](./assets/EC2-S3_filesystem.png)

**IAM Role Permissions:**
- Allows EC2 instances to access S3 File System
- Should follow principle of least privilege

---

### 4️⃣ Configure EC2 Instance

#### Security Group Configuration
![EC2 Security Group](./assets/EC2-SG.png)

**Inbound Rules:**
- Allow necessary protocols (NFS/TCP)

#### Launch EC2 Instance
![EC2 Launch](./assets/EC2.png)

![EC2 Running](./assets/EC2-Run.png)

---

## 🔧 Mount S3 Filesystem to EC2

After creating your EC2 instance, execute the following command to mount the S3 File System:

```bash
curl https://amazon-efs-utils.aws.com/efs-utils-installer.sh | sudo sh -s -- --install-launch-wizard \
--mount-s3files fs-0c12b31af26ae6097 /mnt/s3/fs1
```

![S3 Filesystem Mounted](./assets/EC2-S3-Mounted.png)

Command Breakdown:
- 📥 Downloads the EFS utilities installer
- 📦 Installs the launcher and S3 filesystem utilities
- 🔗 Mounts S3 filesystem at `/mnt/s3/fs1`

<br>

## 📤 Uploading Objects to S3 Bucket
Upload your objects through the AWS Management Console or AWS CLI:

![S3 Objects Uploaded](./assets/S3-Uploads.png)

<br>

## ✅ Test the Integration
Create and Verify Files on EC2

Create a test file directly from EC2 to verify data is synchronized to your S3 bucket:

```bash
# Create a test file with elevated privileges
# Note: 'sh -c' ensures the entire command runs as root, including the redirection '>'
sudo sh -c 'echo "Hello Ahmed Abd Elhamid from EC2" > /mnt/s3/fs1/testing.txt'

# Verify the file was created
cat /mnt/s3/fs1/testing.txt
```

Verify on EC2 Mount
![Files Listed on EC2](./assets/EC2-Uploads.png)

Verify in S3 Console
![Files in S3 Bucket](./assets/EC2-Uploadss.png)

<br>

## 🎯 Key Benefits
- ✅ **Simplified Access** - Access S3 objects like local files
- ✅ **High Performance** - Optimized caching and transfer
- ✅ **Scalability** - Store virtually unlimited amounts of data without provisioning storage capacity in advance
- ✅ **Cost-Effective** - Leverages the scalability and storage economics of Amazon S3
- ✅ **Durability** - Amazon S3 is designed for **99.999999999% (11 9's) annual durability** of objects
- ✅ **Security** - IAM roles and encryption for protection

---

<br>
<br>

## 💡 Why Use S3 Filesystem?

### Traditional S3 API Approach ❌
Your application must explicitly call AWS S3 API operations:

```bash
# Copy TO S3
aws s3 cp file.txt s3://my-bucket/

# Copy FROM S3
aws s3 cp s3://my-bucket/file.txt .
```
Requires:
- SDK integration in application code
- Explicit S3 API calls
- Application rewrite for S3 compatibility

<br>

### S3 Filesystem Approach ✅
Applications that already work with standard filesystem paths can access S3-backed data through the mounted filesystem:

```bash
# Copy files as if it's a local filesystem
cp file.txt /mnt/s3/fs1/

# Read files directly
cat /mnt/s3/fs1/file.txt

# List directory contents
ls /mnt/s3/fs1/
```

> This allows applications that expect filesystem paths to work with S3-backed data without requiring direct integration with the **S3 API**.

<br>

## 🏗️ Architecture
EC2 gets a filesystem interface, while S3 remains the underlying durable object storage.

```bash
                VPC
                 │
        ┌────────┴────────┐
        │                 │
       EC2          Mount Target
        │                 │
        │   TCP 2049      │
        └────────────────►│
                          │
                          ▼
                    S3 File System
                          │
                          ▼
                      S3 Bucket
```
