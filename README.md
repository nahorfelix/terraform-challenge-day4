# Day 4 — Mastering Basic Infrastructure (variables + cluster)

**30-Day Terraform Challenge** · Chapter 2 (pages 60–69) · DRY + clustered web

## Part A — Configurable values (Day 3 + variables)

Everything you need for a **single configurable server** is in **`terraform-challenge-day3`** (`server_port`, `instance_type`, `aws_region`).

## Part B — Clustered web (this folder)

`clustered-alb/` deploys in the **default VPC** (no NAT charges):

- **Application Load Balancer** (HTTP 80) → **Target Group** → **Auto Scaling Group**
- **Min / max** instance counts (curriculum: min **2**, max **5**) — all driven by variables
- **ELB health checks** on the ASG
- **data** sources: default VPC + subnets (multi-AZ for the ALB)

### Run

```powershell
cd terraform-challenge-day4/clustered-alb
copy terraform.tfvars.example terraform.tfvars
terraform init
terraform apply
```

Open `alb_url` in the browser. **Destroy when done** (`terraform destroy`).

### AWS console

- **EC2 → Load Balancers** — see your ALB  
- **EC2 → Auto Scaling Groups** — instances across subnets  
- **Target groups** — healthy targets

### Free Tier note

Running **2+ t2.micro** instances counts against Free Tier; keep runs short.

## Next

**`terraform-challenge-day5`** — state file experiments + ELB verification checklist.
