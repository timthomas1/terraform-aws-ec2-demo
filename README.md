# Terraform AWS EC2 Demo

This project uses **Terraform** to provision an **AWS EC2 instance** and security group.

## What it does
- Creates a security group allowing SSH (port 22)
- Launches an Amazon Linux 2 EC2 instance
- Outputs the public IP for SSH access

## Commands
```bash
terraform init
terraform plan
terraform apply -var="key_name=terraform-demo-key"

##SSH In
ssh -i ~/terraform-demo-key.pem ec2-user@<PUBLIC_IP>

##Cleanup
terraform destroy

