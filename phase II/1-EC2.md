# EC2 — Elastic Compute Cloud

## What it is

EC2 lets you rent a virtual machine in AWS. You pick the operating system, the hardware size, and the region, and AWS gives you a server you can SSH into and run anything on — a Node API, a Python worker, a database, whatever. It is the most fundamental compute service in AWS.

---

## Core concepts

### AMI — Amazon Machine Image
The template that defines the OS and pre-installed software. AWS provides AMIs for Amazon Linux, Ubuntu, Windows, and many others. You can also create your own AMI from a configured instance.

### Instance type
Defines the hardware — CPU, RAM, and network performance. Naming pattern: `t3.micro`, `c5.xlarge`.

| Prefix | Family |
|--------|--------|
| `t` | Burstable general purpose |
| `c` | Compute optimized |
| `r` | Memory optimized |
| `m` | Balanced |

The number is the generation. The suffix is the size: nano, micro, small, medium, large, xlarge, 2xlarge.

For free tier: use `t2.micro` or `t3.micro`.

### Key pair
How you SSH into your instance. AWS generates a public/private key pair. The public key goes on the instance, you download the private `.pem` file once. You never get it again — do not lose it.

### Security group
A virtual firewall attached to your instance. Controls inbound and outbound traffic. By default everything is blocked — you open only what you need.

### Elastic IP
A static public IP address you can attach to an instance. By default, EC2 instances get a public IP that changes every time you stop and start. If you need a permanent IP, allocate an Elastic IP.

### EBS — Elastic Block Store
The disk attached to your instance. A network-attached volume that persists independently of the instance. If you stop the instance, the EBS volume keeps your data. Think of it as an external hard drive in the cloud.

---

## Launching an instance via CLI

```bash
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t3.micro \
  --key-name my-key-pair \
  --security-group-ids sg-0abc123 \
  --region eu-west-3
```

## Common CLI commands

```bash
# list running instances
aws ec2 describe-instances --region eu-west-3

# stop an instance
aws ec2 stop-instances --instance-ids i-0abc123 --region eu-west-3

# start an instance
aws ec2 start-instances --instance-ids i-0abc123 --region eu-west-3

# terminate (permanently destroy) an instance
aws ec2 terminate-instances --instance-ids i-0abc123 --region eu-west-3

# describe security groups
aws ec2 describe-security-groups --region eu-west-3
```

## SSH into your instance

```bash
chmod 400 my-key.pem
ssh -i my-key.pem ubuntu@<public-ip>
```

---

## User Data — running scripts on boot

Pass a shell script that runs automatically on first boot to automate setup:

```bash
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t3.micro \
  --user-data file://setup.sh \
  --region eu-west-3
```

Where `setup.sh` installs Node, pulls your repo, starts your app, etc.

---

## Stopping vs terminating

| Action | What happens |
|--------|--------------|
| Stop | Like shutting down — keeps EBS volume and data |
| Terminate | Permanently destroys the instance and root volume |

Be careful with terminate — it is irreversible.

---

## Common mistakes

- Leaving port 22 open to `0.0.0.0/0` — restrict SSH to your own IP only
- Opening all ports in security groups — follow least privilege
- Leaving instances running when not in use — they cost money even idle
- Confusing stop with terminate