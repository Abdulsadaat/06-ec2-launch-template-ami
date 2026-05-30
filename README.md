# 🖥️ EC2 Launch Templates & Custom AMI Management

> **AWS Lab Project** | EC2 · Launch Templates · AMI · EBS · Key Pairs · Security Groups · RDP · User Data

---

## 📋 Project Overview

This project covers the full EC2 lifecycle: creating reusable launch templates, building custom Amazon Machine Images (AMIs) from running instances, attaching EBS storage volumes, and connecting to both Linux and Windows instances. The goal is to build a repeatable compute layer — configure once, deploy many times with zero manual setup.

Completed as multiple timed challenge labs requiring real configuration with no ability to pause or revert.

---

## 🏗️ Architecture Diagram

```
                    ┌──────────────────────────────────────┐
                    │         LAUNCH TEMPLATE               │
                    │                                      │
                    │  AMI: Custom Web Server AMI          │
                    │  Instance Type: t3.micro             │
                    │  Key Pair: lab-key-pair              │
                    │  Security Group: web-sg              │
                    │  EBS Root: 20 GB gp3                 │
                    │  EBS Data:  10 GB gp3 (attached)     │
                    │  User Data: bootstrap.sh             │
                    │  IAM Profile: ec2-ssm-profile        │
                    └──────────────────┬───────────────────┘
                                       │ Launch instances from template
                    ┌──────────────────▼───────────────────┐
                    │                                      │
                    │  EC2 Instance #1    EC2 Instance #2  │
                    │  (from template)    (from template)  │
                    │                                      │
                    │  Identical config   Identical config │
                    │  No manual setup    No manual setup  │
                    └──────────────────────────────────────┘

AMI Creation Flow:
  Running Instance (configured) → Create Image → Custom AMI → Launch Template → New Instances
```

---

## 🔧 AWS Services Used

| Service | Purpose |
|---|---|
| **EC2 Launch Template** | Blueprint for launching identical, preconfigured instances |
| **Amazon Machine Image (AMI)** | Snapshot of a configured instance — used as a template base |
| **EBS (Elastic Block Store)** | Persistent storage attached to EC2 instances |
| **Key Pair** | RSA key for SSH (Linux) or password decryption (Windows RDP) |
| **Security Group** | Firewall rules controlling access to the instance |
| **User Data** | Automation script that runs at instance boot |
| **SSM Session Manager** | Secure access without SSH — no port 22 needed |

---

## 🚀 Step-by-Step Build

### Step 1: Create a Key Pair

```bash
# Key pair needed for initial access and Windows RDP password decryption
aws ec2 create-key-pair \
  --key-name "lab-key-pair" \
  --key-type rsa \
  --key-format pem \
  --query 'KeyMaterial' \
  --output text > lab-key-pair.pem

# Set correct permissions (Linux/Mac)
chmod 400 lab-key-pair.pem

echo "Key pair created: lab-key-pair.pem"
echo "Store this securely — you cannot retrieve it again"
```

### Step 2: Create Security Group

```bash
# Creates web-sg: allow HTTP from internet, no open SSH
WEB_SG=$(aws ec2 create-security-group \
  --group-name "web-sg" \
  --description "Web server - HTTP only" \
  --vpc-id $VPC_ID \
  --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress \
  --group-id $WEB_SG --protocol tcp --port 80 --cidr 0.0.0.0/0

aws ec2 authorize-security-group-ingress \
  --group-id $WEB_SG --protocol tcp --port 443 --cidr 0.0.0.0/0

# For Windows RDP (only from your IP)
# aws ec2 authorize-security-group-ingress \
#   --group-id $WEB_SG --protocol tcp --port 3389 --cidr YOUR_IP/32

echo "Security Group: $WEB_SG"
```

### Step 3: Launch Base Instance and Configure It

```bash
# Launch a base instance to configure and convert to AMI
BASE_INSTANCE=$(aws ec2 run-instances \
  --image-id ami-0c02fb55956c7d316 \
  --instance-type t3.micro \
  --key-name lab-key-pair \
  --security-group-ids $WEB_SG \
  --subnet-id $SUBNET_ID \
  --iam-instance-profile Name="ec2-ssm-profile" \
  --user-data file://scripts/bootstrap-webserver.sh \
  --block-device-mappings '[
    {
      "DeviceName": "/dev/xvda",
      "Ebs": { "VolumeSize": 20, "VolumeType": "gp3", "DeleteOnTermination": true }
    },
    {
      "DeviceName": "/dev/xvdf",
      "Ebs": { "VolumeSize": 10, "VolumeType": "gp3", "DeleteOnTermination": false }
    }
  ]' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=base-web-server}]' \
  --query 'Instances[0].InstanceId' \
  --output text)

echo "Base instance: $BASE_INSTANCE"
echo "Connect via SSM and configure your web server..."
echo "Then run Step 4 to create the AMI"
```

### Step 4: Create Custom AMI from Running Instance

```bash
# Stop the instance first for a clean, consistent snapshot
aws ec2 stop-instances --instance-ids $BASE_INSTANCE
aws ec2 wait instance-stopped --instance-ids $BASE_INSTANCE

# Create AMI
CUSTOM_AMI=$(aws ec2 create-image \
  --instance-id $BASE_INSTANCE \
  --name "custom-webserver-ami-$(date +%Y%m%d)" \
  --description "Pre-configured web server with Apache and custom config" \
  --no-reboot \
  --query 'ImageId' \
  --output text)

echo "Creating AMI: $CUSTOM_AMI (this takes a few minutes)"
aws ec2 wait image-available --image-ids $CUSTOM_AMI
echo "✅ AMI is available: $CUSTOM_AMI"
```

### Step 5: Create Launch Template from Custom AMI

```bash
aws ec2 create-launch-template \
  --launch-template-name "webserver-launch-template" \
  --version-description "v1 - custom AMI with Apache" \
  --launch-template-data "{
    \"ImageId\": \"${CUSTOM_AMI}\",
    \"InstanceType\": \"t3.micro\",
    \"KeyName\": \"lab-key-pair\",
    \"SecurityGroupIds\": [\"${WEB_SG}\"],
    \"IamInstanceProfile\": { \"Name\": \"ec2-ssm-profile\" },
    \"BlockDeviceMappings\": [
      {
        \"DeviceName\": \"/dev/xvda\",
        \"Ebs\": { \"VolumeSize\": 20, \"VolumeType\": \"gp3\" }
      }
    ],
    \"TagSpecifications\": [
      {
        \"ResourceType\": \"instance\",
        \"Tags\": [{\"Key\": \"Name\", \"Value\": \"webserver-from-template\"}]
      }
    ]
  }"

echo "✅ Launch template created: webserver-launch-template"
```

### Step 6: Launch New Instance from Template

```bash
# Any new instance launched from this template is pre-configured
# No manual setup required — web server is already installed and ready
aws ec2 run-instances \
  --launch-template LaunchTemplateName=webserver-launch-template,Version='$Latest' \
  --subnet-id $SUBNET_ID \
  --count 1

echo "New pre-configured instance launched from template"
```

---

## 🪟 Windows EC2 — RDP Connection

```bash
# Step 1: Launch Windows instance
WIN_INSTANCE=$(aws ec2 run-instances \
  --image-id ami-WINDOWS-AMI-ID \
  --instance-type t3.medium \
  --key-name lab-key-pair \
  --security-group-ids $WEB_SG \
  --subnet-id $SUBNET_ID \
  --query 'Instances[0].InstanceId' \
  --output text)

# Step 2: Wait for instance to be ready (Windows takes longer)
aws ec2 wait instance-status-ok --instance-ids $WIN_INSTANCE

# Step 3: Get RDP password (decrypted using your private key)
aws ec2 get-password-data \
  --instance-id $WIN_INSTANCE \
  --priv-launch-key lab-key-pair.pem

# Step 4: Download RDP file
aws ec2 describe-instances \
  --instance-ids $WIN_INSTANCE \
  --query 'Reservations[0].Instances[0].PublicDnsName' \
  --output text
# Use this hostname in Windows Remote Desktop Connection
```

---

## 📁 Repository Structure

```
06-ec2-launch-template-ami/
├── README.md
├── scripts/
│   ├── 01-create-keypair.sh
│   ├── 02-create-security-group.sh
│   ├── 03-launch-base-instance.sh
│   ├── 04-create-ami.sh
│   ├── 05-create-launch-template.sh
│   └── 06-windows-rdp.sh
└── user-data/
    └── bootstrap-webserver.sh
```

---

## 💡 Key Takeaways

1. **Stop the instance before creating an AMI** — running instance AMIs can have filesystem inconsistencies
2. **Launch templates replace launch configurations** — they support versioning and more features
3. **EBS data volumes don't delete on termination by default** — set `DeleteOnTermination: false` intentionally for persistent data
4. **AMIs are regional** — you must copy an AMI to use it in another region
5. **Windows RDP password takes 4+ minutes** to be available after launch — AWS needs time to encrypt and store it

---

## 🔗 Related Projects

- [03 - Auto Scaling & Load Balancer](../03-auto-scaling-load-balancer)
- [02 - Highly Available Multi-Tier Web Application](../02-ha-multitier-webapp)

---

*Built by Abdul Nazir Sadaat | AWS Cloud Engineer | Rancho Cordova, CA*
