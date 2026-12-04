# AWS cost, IAM review and first-30-minutes runbook

Status: the Terraform in `infra/terraform` has **never been applied**. Nothing below was measured on a live account. Figures are estimates and prices change, so confirm them in the AWS Pricing Calculator before you rely on them.

## What it costs to run

One small instance does the work. Everything else is pay-per-use and tiny at this scale.

| Resource | What it is | Cost notes |
|---|---|---|
| EC2 `t3.micro` (default) | the engine container | about $0.0112 per hour in `ap-south-1`, so roughly $8 a month if left on 24/7 (public price list, checked December 2026) |
| EBS root volume | 12 GB, encrypted | a few cents to about a dollar a month |
| Public IPv4 address | the engine box in the default VPC | AWS charges per public IPv4 address per hour (verify the current rate) |
| S3 audit bucket | versioned, 30 days to infrequent access, deleted after a year | pennies while the audit log is small |
| SNS | email alerts | effectively free at this volume |
| CloudWatch | detailed monitoring, one alarm, agent metrics | small, grows with the number of watched instances |

Not included: the instances you point NeuroOps at. They are your own cost.

Rule of thumb: expect single-digit dollars a month for the engine box, and treat that as an estimate until you have a real bill.

**Set a budget alert before applying anything**: AWS Budgets, a small monthly amount, email to yourself.

## IAM review (what the engine role can do)

Read from `infra/terraform/main.tf`.

| Permission | Scope | Why it is there |
|---|---|---|
| CloudWatch and EC2 read calls, ASG describe | all resources | read-only, cannot change anything |
| `ec2:RebootInstances`, `StopInstances`, `StartInstances` | only instances tagged `neuroops:managed=true` | the safe fixes |
| `ssm:SendCommand` | tagged instances, and only the `AWS-RunShellScript` document | clean a disk, restart a service |
| `autoscaling:SetDesiredCapacity` | only groups tagged `neuroops:managed=true` | add an instance |
| `ec2:ModifyInstanceCreditSpecification` | **all resources** (AWS cannot scope it by tag) | the "unlimited credits" action, which always needs a person's approval in code |
| `ssm:GetParameter` | only `/neuroops/*` | the two secrets |
| S3 put and get | only the `audit/*` prefix of its own bucket | the audit archive |
| `sns:Publish` | only its own topic | alerts |

### Risks to know about
- **Shell access is powerful.** `AWS-RunShellScript` lets the engine run commands as root on tagged instances. The tag limits where, not what. Tag only machines you are happy for it to touch.
- **The credit-mode permission is not tag-scoped.** The guard is in application code, not in IAM.
- **The API is plain HTTP**, limited to one allowed address. Put it behind a load balancer with TLS before opening it up.
- **Single instance, local state.** The database is SQLite on the root volume and Redis is the in-memory fake. Replacing the instance loses local state. The S3 archive keeps the audit log.
- **Open outbound traffic.** The security group allows all egress (needed to pull the image and reach AWS APIs).
- **Default VPC and a public address.** Fine for a demo, not for production.
- No SSH: access is through Session Manager, and the instance requires IMDSv2.

The CI `security` job (pip-audit and checkov) is advisory for now. Expect checkov to flag some of the items above. Fix each or write down why it is accepted, then make the job required.

## First 30 minutes on a real account

1. **Budget alert** in AWS Budgets, then billing email confirmed.
2. **Create the two secrets by hand** (see `infra/terraform/README.md`): `/neuroops/jwt-secret` and `/neuroops/admin-password` as SecureString parameters.
3. **Plan first.** `terraform -chdir=infra/terraform init`, then `plan` with `alert_email`, `api_allowed_cidr` (your own IP as `/32`) and `image_uri`. Read every line of the plan.
4. **Apply in the safest mode**: `engine_mode = "shadow"` and `engine_source = "sim"` (the defaults).
5. **Confirm the SNS email** from your inbox, or no alert will arrive.
6. **Open the API** from your allowed address and check `/ready` and `/dashboard/`.
7. **Watch one real instance.** Tag a test instance `neuroops:managed=true`, set `engine_source = "cloudwatch"`, and leave `engine_live_actions = false` so it only alerts.
8. **Read the audit log for a few days** before moving to approval or auto.

## Tearing it down
`terraform destroy` removes everything it created, with one catch: the audit bucket is **versioned and has no `force_destroy`**, so destroy fails if it holds objects. Empty the bucket (all versions) first, or add `force_destroy = true` to the bucket for a throwaway run.
