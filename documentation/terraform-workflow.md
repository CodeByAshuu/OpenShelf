# OpenShelf – Terraform Workflow

This document explains how **Terraform** provisions and manages the AWS cloud infrastructure for OpenShelf inside [`devops/terraform/`](../devops/terraform/).

---

## 1. Design Principles & Scope

The Terraform configuration creates a minimal, security-hardened, cost-conscious AWS environment in **`ap-southeast-2` (Sydney)**:
- Single public subnet inside a dedicated VPC (no NAT Gateway, no Application Load Balancer).
- One Ubuntu 24.04 LTS EC2 instance (`t3.micro` by default, configurable via `var.instance_type`).
- Operator-restricted SSH (`22`) and Nagios (`8080`) ingress using `var.my_public_ip`.
- Encrypted root EBS volume (`gp3`, `20 GiB`) and mandatory **IMDSv2**.

---

## 2. File Breakdown

| File | Purpose |
|---|---|
| [`main.tf`](../devops/terraform/main.tf) | Pins Terraform `>= 1.17.0` and AWS provider `~> 5.0` using `var.aws_region` |
| [`variables.tf`](../devops/terraform/variables.tf) | Input variables for project, region, CIDR blocks, `my_public_ip`, SSH key path, instance type, and volume size |
| [`data.tf`](../devops/terraform/data.tf) | Queries Canonical (`099720109477`) for the latest official Ubuntu 24.04 (`noble`) `x86_64` `gp3` AMI |
| [`locals.tf`](../devops/terraform/locals.tf) | Builds naming prefix `${var.project_name}-${var.environment}` (`openshelf-dev`) and `common_tags` |
| [`resources.tf`](../devops/terraform/resources.tf) | Defines VPC, IGW, Public Subnet, Route Table + Association, Security Group, Key Pair, and EC2 Instance |
| [`outputs.tf`](../devops/terraform/outputs.tf) | Exports `instance_id`, `instance_public_ip`, `instance_public_dns`, `ssh_command`, `ami_id`, `vpc_id`, `security_group_id`, `nagios_url` |
| [`user_data.sh.tpl`](../devops/terraform/user_data.sh.tpl) | Cloud-init bootstrap script installing Docker Engine + Docker Compose plugin on first EC2 boot |
| [`.terraform.lock.hcl`](../devops/terraform/.terraform.lock.hcl) | Committed provider dependency lock file for reproducible runs |
| `terraform.tfvars` | Operator-local variable file supplying `my_public_ip` (gitignored) |

---

## 3. Resource Provisioning Flow

```mermaid
flowchart TD
    DATA["data.aws_ami.ubuntu_24_04\n(Canonical Ubuntu 24.04 AMI)"] --> EC2
    VPC["aws_vpc.main\n10.0.0.0/16"] --> IGW["aws_internet_gateway.main"]
    VPC --> SUB["aws_subnet.public\n10.0.1.0/24 (ap-southeast-2a)"]
    VPC --> RT["aws_route_table.public\n0.0.0.0/0 -> IGW"]
    IGW --> RT
    SUB --> RTA["aws_route_table_association.public"]
    RT --> RTA
    VPC --> SG["aws_security_group.openshelf\n22,8080: my_public_ip | 80,443: 0.0.0.0/0"]
    KEY["aws_key_pair.openshelf\n(~/.ssh/openshelf-aws.pub)"] --> EC2
    SUB --> EC2
    SG --> EC2["aws_instance.openshelf\nIMDSv2 + Encrypted 20GiB gp3 EBS"]
    UD["user_data.sh.tpl\nInstall Docker CE + Compose"] --> EC2
```

### Key Configuration Details (`resources.tf`)
- **EC2 Metadata Hardening**: `metadata_options` enforces `http_endpoint = "enabled"`, `http_tokens = "required"` (IMDSv2), and `http_put_response_hop_limit = 1`.
- **AMI Stability**: `lifecycle { ignore_changes = [ami] }` prevents Terraform from destroying and recreating the running server simply because Canonical publishes a newer Ubuntu 24.04 AMI patch.
- **No Secret Leakage**: Only the SSH **public key** (`~/.ssh/openshelf-aws.pub`) is read by `aws_key_pair.openshelf`.

---

## 4. Standard Execution Workflow

Run all commands from WSL2 inside `devops/terraform/`:

```bash
cd "/mnt/c/Users/ASUS/Documents/PROJECTS/2 Ongoing Projects/Ebook/devops/terraform"
```

### Step 1: Configure `terraform.tfvars`
Check your current public IP and set `my_public_ip` in `terraform.tfvars`:
```bash
curl -s https://checkip.amazonaws.com
```
```hcl
my_public_ip = "<YOUR_PUBLIC_IP>/32"
```

### Step 2: Format, Initialize, and Validate
```bash
terraform fmt
terraform init
terraform validate
```

### Step 3: Preview Changes (`plan`)
```bash
terraform plan
```
- On initial creation, expected output is `Plan: 8 to add, 0 to change, 0 to destroy.`
- When only `my_public_ip` changes, expected output is `Plan: 0 to add, 1 to change, 0 to destroy.` (in-place Security Group ingress update).

### Step 4: Apply Changes (`apply`)
```bash
terraform apply
```
Review the plan and type `yes` to confirm.

### Step 5: Read Outputs for Ansible
```bash
terraform output -raw instance_public_ip
terraform output -raw ssh_command
terraform output -raw nagios_url
```

---

## 5. Day-2 Operations

### Updating Operator IP (When ISP IP Changes)
If SSH or Nagios times out (`Connection timed out`) because your home/mobile IP rotated:
1. Check current IP: `curl -s https://api.ipify.org`
2. Update `my_public_ip = "<NEW_IP>/32"` in `devops/terraform/terraform.tfvars`.
3. Run `terraform apply` (updates `aws_security_group.openshelf` in-place without touching the EC2 instance).

### Refreshing Outputs After EC2 Stop/Start
When an EC2 instance is stopped and started from AWS Console, its dynamic public IP changes. Refresh state/outputs if needed:
```bash
terraform apply -refresh-only
terraform output -raw instance_public_ip
```

### Destroying Infrastructure (Permanent Cleanup)
```bash
terraform destroy
```
*(Never run `terraform destroy` when you only want to pause AWS billing — stop the EC2 instance from AWS Console instead.)*

---

## Related Documentation

- [System Architecture](./system-architecture.md)
- [DevOps Workflow](./devops-workflow.md)
- [Ansible Workflow](./ansible-workflow.md)
- [Nagios Workflow](./nagios-workflow.md)
