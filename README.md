# AWS SSM Session Manager Demo

Terraform code that launches three private EC2 instances in Singapore
(`ap-southeast-1`) and lets you get a shell on them **without** SSH keys, a
bastion host, a public IP, or a NAT gateway.

Everything goes through AWS Systems Manager Session Manager over VPC
interface endpoints (PrivateLink), so the instances never touch the internet.

---

## What gets built

| Resource | Details |
|---|---|
| VPC | `10.0.0.0/16`, DNS hostnames enabled |
| Public subnets | `10.0.1.0/24`, `10.0.2.0/24`, `10.0.3.0/24` (created, but unused) |
| Private subnets | `10.0.253.0/24`, `10.0.254.0/24`, `10.0.255.0/24`, one per AZ |
| Route tables | One per private subnet, **no routes** — no internet path at all |
| EC2 instances | 3 × `t2.micro`, Ubuntu 24.04, one per private subnet |
| IAM role | `frontend-session-manager-role` with the `AmazonSSMManagedInstanceCore` managed policy |
| Instance profile | Attached to all three instances |
| VPC endpoints | Interface endpoints for `ssm`, `ssmmessages`, `ec2messages` in all three private subnets |
| Security groups | One for the instances, one for the endpoints |

There is no internet gateway and no NAT gateway. Both are written in
`fe-vpc.tf` but left commented out on purpose — the point of the demo is that
you don't need them.

---

## How the connection works

```
   You (laptop)
        |
        |  HTTPS / WebSocket
        v
   Session Manager service  (AWS managed)
        ^
        |  PrivateLink
        |
   ssmmessages interface endpoint   (ENI with a private IP in your subnet)
        ^
        |  HTTPS, port 443, outbound only
        |
   SSM Agent on the EC2 instance
```

The key idea: **both ends dial outward** and meet at the Session Manager
service in the middle. The agent on the instance opens the connection; nothing
ever connects inward. That is why the instance security group has no inbound
rules at all and the instances have no public IP.

The three endpoints do different jobs:

- **`ssmmessages`** — carries the actual session (the interactive shell). Required.
- **`ssm`** — the Systems Manager API, used by the agent to register and send heartbeats. Required.
- **`ec2messages`** — the older agent message channel, used by Run Command. Not needed for Session Manager alone, but included so Run Command also works.

Ubuntu 24.04 AMIs from Canonical ship with the SSM Agent already installed, so
there is no `user_data` script in this repo.

---

## Before you start

**1. Terraform and the AWS CLI**

- Terraform `>= 1.12.2`
- AWS provider `>= 6.5.0` (Terraform downloads this for you)
- AWS CLI v2

If you use [asdf](https://asdf-vm.com/), set the versions for this folder:

```bash
asdf set terraform 1.12.2
asdf set awscli 2.37.9
```

(On asdf 0.15 or older the command is `asdf local` instead of `asdf set`.)

**2. AWS credentials**

`providers.tf` hardcodes the profile name:

```hcl
provider "aws" {
  region  = var.region
  profile = "master-iam-admin"
}
```

So you need a profile called `master-iam-admin` in `~/.aws/credentials` and
`~/.aws/config`. Either create one, or edit `providers.tf` to use your own
profile name. Check it works:

```bash
aws sts get-caller-identity --profile master-iam-admin
```

**3. The Session Manager plugin**

`aws ssm start-session` needs a separate plugin that does *not* come with the
AWS CLI. A copy is included in this repo (`session-manager-plugin.deb`,
version 1.2.896.0, amd64):

```bash
sudo dpkg -i session-manager-plugin.deb
session-manager-plugin --version
```

For other operating systems, see the
[AWS install guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html).

---

## Deploy

```bash
terraform init
terraform plan
terraform apply
```

All variables have defaults, so there is no `terraform.tfvars` to fill in.
To change the region, instance type, or CIDR blocks, edit `variables.tf` or
pass `-var` on the command line:

```bash
terraform apply -var="fe_instance_type=t3.micro"
```

Apply takes a few minutes — the three interface endpoints are the slow part.

---

## Connect to an instance

After apply, Terraform prints ready-to-paste commands:

```bash
terraform output session_manager_commands
```

Then run one of them:

```bash
export AWS_PROFILE=master-iam-admin
aws ssm start-session --target i-0123456789abcdef0
```

You land in a shell as the `ssm-user` account. Type `exit` to leave.

Other useful outputs:

```bash
terraform output instance_ids
terraform output vpc_endpoints
terraform output session_manager_role_arn
```

---

## If it doesn't connect

Give the instances **two to three minutes** after `apply` finishes. The agent
needs time to register with Systems Manager.

Then check which instances the service can actually see:

```bash
aws ssm describe-instance-information \
  --query 'InstanceInformationList[].{Id:InstanceId,Ping:PingStatus,Agent:AgentVersion}' \
  --output table
```

You want your instance listed with `PingStatus: Online`. If it is missing,
work through these in order:

| Symptom | What to check |
|---|---|
| `TargetNotConnected` | Instance not registered yet, or the agent can't reach the endpoints. Start with the table above. |
| Instance missing from the table | Is the instance profile attached? `aws ec2 describe-instances --instance-ids <id> --query 'Reservations[].Instances[].IamInstanceProfile'` |
| Still missing | Are all three VPC endpoints in `available` state, and do they cover the instance's subnet? |
| Still missing | Does the instance security group allow outbound 443 to the endpoint security group? |
| Still missing | Are `enable_dns_support` and `enable_dns_hostnames` both true on the VPC? Private DNS on the endpoints needs both, or the agent resolves the public SSM address and fails. |
| `SessionManagerPlugin is not found` | The plugin isn't installed — see the prerequisites above. |

---

## Clean up

```bash
terraform destroy
```

**Do this when you're finished.** Interface endpoints are billed per hour per
availability zone, and this stack creates three endpoints across three AZs —
nine ENIs in total. That is the biggest line item here, more than the three
`t2.micro` instances put together.

---

## Files

| File | What's in it |
|---|---|
| `versions.tf` | Required Terraform and AWS provider versions |
| `providers.tf` | AWS provider config (region and profile) |
| `variables.tf` | All input variables, with defaults |
| `fe-vpc.tf` | VPC, subnets, route tables (IGW and NAT commented out) |
| `fe-private-instances.tf` | AMI lookup and the three EC2 instances |
| `session-manager.tf` | IAM role, security groups, the three VPC endpoints |
| `outputs.tf` | Instance IDs, endpoint IDs, role ARN, connect commands |
| `session-manager-plugin.deb` | Session Manager plugin installer for Ubuntu/Debian |

---

## Notes and limitations

- **No internet access from the instances.** No IGW, no NAT, and the private
  route tables have no routes. `apt update` will not work. This is deliberate.
  If you want package updates, uncomment the IGW and NAT gateway blocks in
  `fe-vpc.tf` and add a `0.0.0.0/0` route to the private route tables — but
  note that this weakens the "fully isolated" story the demo is making.
- **The public subnets are unused.** They are created but have no route table
  association and nothing in them. They exist so the NAT gateway has somewhere
  to live if you enable it later.
- **Session logging is not configured.** For a real deployment you would send
  session logs to CloudWatch Logs or S3 and set an SSM session document
  preference. Not included here to keep the demo small.
- **No S3 gateway endpoint.** You'd need one if you later add session logging
  to S3 or SSM patching.
- **The profile name is hardcoded** in `providers.tf`. Fine for a demo, but for
  anything shared you'd make it a variable or drop it entirely and rely on
  `AWS_PROFILE`.
