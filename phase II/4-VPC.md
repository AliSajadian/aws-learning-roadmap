# VPC — Virtual Private Cloud

## What it is

A VPC is a private network inside AWS that you define. Every resource you create in AWS — EC2 instances, RDS databases, Lambda functions, ECS containers — lives inside a VPC. Think of it like your own isolated section of the AWS data center with its own IP address range, routing rules, and network boundaries.

When you create an AWS account, AWS automatically creates a default VPC in every region. For learning and simple projects you can use the default VPC and not think about networking at all. But for production, you build your own VPC with proper network segmentation — some resources public-facing, others completely private with no internet access.

## Why developers need to understand this

The most common scenario where VPC becomes concrete for a backend developer is this: you have a Lambda function that needs to connect to an RDS database. RDS should never be publicly accessible on the internet. So you put RDS in a private subnet inside your VPC, and you configure your Lambda to also run inside that VPC so it can reach the database. Without understanding VPC basics, you'll spend hours debugging why your Lambda can't connect to your database.

## Core concepts

- **CIDR block** — The IP address range for your VPC. When you create a VPC you pick something like `10.0.0.0/16` which gives you 65,536 IP addresses to assign to resources inside the VPC. All resources in the VPC get an IP from this range.

- **Subnet** — A subdivision of your VPC's IP range, tied to a specific Availability Zone. A subnet with range `10.0.1.0/24` gives you 256 addresses in that AZ. Subnets come in two types — public and private — and that distinction is everything.

- **Public subnet** — One that has a route to the internet through an Internet Gateway. Resources in a public subnet can send and receive traffic from the internet if they have a public IP. Your load balancers and NAT Gateways live here.

- **Private subnet** — Has no direct route to the internet. Resources here — your RDS database, your backend EC2 instances, your Lambda functions — cannot be reached from the internet and cannot initiate outbound connections to the internet by default. This is where sensitive infrastructure lives.

- **Internet Gateway (IGW)** — A horizontally scaled, redundant AWS component you attach to a VPC to allow traffic between the VPC and the internet. Without an IGW, nothing in your VPC can reach the internet and nothing from the internet can reach your VPC.

- **NAT Gateway** — Sits in a public subnet and allows resources in private subnets to initiate outbound connections to the internet — to download packages, call third-party APIs — without being reachable from the internet themselves. Inbound connections from the internet are blocked. NAT Gateways cost money — about $0.045 per hour plus data transfer charges. This is one of the bigger surprise costs in AWS for beginners.

- **Route table** — A set of rules that determines where network traffic is directed. Every subnet is associated with a route table. A public subnet's route table has a rule saying all traffic to `0.0.0.0/0` goes to the Internet Gateway. A private subnet's route table either has no internet route, or has one pointing to the NAT Gateway.

- **Security group** — A stateful firewall attached to individual resources — an EC2 instance, an RDS database, a Lambda function. It controls which ports and protocols are allowed in and out. The same concept applies to everything in your VPC. Your RDS instance's security group might only allow inbound traffic on port 5432 from security groups attached to your Lambda functions.

## Typical VPC architecture for a web app

A well-structured production VPC in a single region with three AZs looks like this in concept:

You create the VPC with CIDR `10.0.0.0/16`. Then you create six subnets — two public and two private across two AZs is the minimum, three of each across three AZs is better.

- **Public subnets** — `10.0.1.0/24` in AZ-a, `10.0.2.0/24` in AZ-b, `10.0.3.0/24` in AZ-c. These have a route to the Internet Gateway. Your Application Load Balancer lives here.

- **Private subnets** — `10.0.11.0/24` in AZ-a, `10.0.12.0/24` in AZ-b, `10.0.13.0/24` in AZ-c. These route outbound internet traffic through the NAT Gateway. Your RDS database, your EC2 backend instances, your Lambda functions live here.

The Internet Gateway is attached to the VPC. The NAT Gateway sits in one of the public subnets. Traffic flows like this:
internet → Internet Gateway → Load Balancer in public subnet → EC2 or Lambda in private subnet → RDS in private subnet


## Putting Lambda inside a VPC

By default, Lambda runs outside any VPC — it has internet access but cannot reach resources in your private subnets. To connect Lambda to RDS, you must attach it to your VPC.

**In the console:** Lambda function → Configuration → VPC → edit → select your VPC, select your private subnets, select a security group.

**With the CLI:**
```bash
aws lambda update-function-configuration \
  --function-name my-api \
  --vpc-config SubnetIds=subnet-0abc,subnet-0def,SecurityGroupIds=sg-0xyz \
  --region eu-west-3

  Once Lambda is in your VPC, it can reach RDS on its private IP. However, Lambda now loses internet access unless you have a NAT Gateway. If your Lambda needs to call external APIs while also accessing RDS, you need the NAT Gateway. This is why NAT Gateway costs matter — you're often paying for it just to let your Lambda functions make outbound HTTP calls.

Security groups in practice
The way you wire security groups together is more important than the IP rules. Instead of saying "allow traffic from IP 10.0.1.5", you say "allow traffic from any resource that has security group sg-0abc attached". This is called security group referencing and it's how you build clean network access rules.

