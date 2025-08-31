# SecurityGroup-NACL
Tutorial about how security group and Nacl works in AWS
# AWS Security Groups and Network ACLs

A practical, step by step guide that explains what Security Groups and Network ACLs are in AWS, how they differ, and how to create and attach them. The guide uses both the AWS Console and the AWS CLI.

---

## What you will achieve

* Understand Security Groups and Network ACLs, including how traffic is evaluated
* Create a Security Group, add inbound and outbound rules, and attach it to an EC2 instance
* Create a Network ACL, add inbound and outbound rules, and associate it with a subnet in a VPC
* Apply best practices and troubleshoot common connectivity issues

---

## Prerequisites

* An AWS account with permissions for EC2 and VPC
* A VPC with at least one subnet and an Internet Gateway if you plan to reach the instance from the internet
* An EC2 instance to attach the Security Group to, or the ability to launch one
* AWS CLI v2 installed and configured with credentials and default region

---

## Key concepts, quickly

### Security Group

* Virtual firewall at the **instance** or **ENI** level
* **Stateful**. Return traffic is automatically allowed
* Only **allow** rules. You do not write explicit deny rules
* Evaluated for each packet that reaches the instance ENI
* Can reference other Security Groups as sources or destinations

### Network ACL (NACL)

* Stateless packet filter at the **subnet** boundary
* Supports **allow** and **deny** entries
* Rules are evaluated by rule number. The **first match wins**
* Separate inbound and outbound rule lists
* Default NACL allows all traffic. A new custom NACL denies all until you add allow rules

### Quick comparison

| Feature       | Security Group                   | Network ACL                                  |
| ------------- | -------------------------------- | -------------------------------------------- |
| Scope         | ENI or instance                  | Subnet                                       |
| Stateful      | Yes                              | No                                           |
| Allow or deny | Allow only                       | Allow and deny                               |
| Rule order    | No order, all evaluated          | Lowest rule number first, first match wins   |
| Defaults      | Outbound allow all, inbound none | Default NACL allow all, custom NACL deny all |
| Common use    | App level access control         | Subnet level guardrail and coarse filtering  |

---

## How traffic evaluation works

* Security Group is stateful. If inbound is allowed on TCP 80 from a client, the response back to the client is allowed automatically
* NACL is stateless. If you allow outbound to the internet, you must also allow the corresponding return traffic inbound on the ephemeral port range
* For public web servers that also perform OS updates or call external APIs, add NACL rules that allow return traffic on ephemeral ports

**Typical ephemeral port ranges**

* 1024 to 65535 works for most Linux distributions and for AWS managed services
* Windows often uses 49152 to 65535 by default

---

## Part A. Create and attach a Security Group

### A1. Create a Security Group in the Console

1. Open **VPC** in the AWS Console, then **Security Groups**, then **Create security group**
2. Name: `web-sg`
3. Description: `Security Group for public web server`
4. VPC: select your VPC
5. **Inbound rules**. Add:

   * Type: **HTTP**. Source: `0.0.0.0/0` and `::/0` if using IPv6. Description: `Public HTTP`
   * Type: **HTTPS**. Source: `0.0.0.0/0` and `::/0`. Description: `Public HTTPS`
   * Type: **SSH**. Source: your admin IP, for example `203.0.113.10/32`. Description: `Admin SSH`
6. **Outbound rules**. Keep **All traffic** to `0.0.0.0/0` and `::/0`, or restrict if you have a known destination list
7. Create the Security Group

### A2. Attach the Security Group to an EC2 instance in the Console

1. Open **EC2** in the Console
2. Select the instance. Choose **Actions** then **Networking** then **Change security groups**
3. Select `web-sg` and any other existing groups you need, then **Apply**

### A3. AWS CLI equivalent for Security Group

> Replace placeholders like `vpc-1234567890abcdef0`, `sg-xxxxxxxx`, `i-xxxxxxxx`, and your CIDRs

Create the Security Group:

```bash
aws ec2 create-security-group \
  --group-name web-sg \
  --description "Security Group for public web server" \
  --vpc-id vpc-1234567890abcdef0
```

Capture the new group id in a variable for convenience:

```bash
SG_ID=$(aws ec2 describe-security-groups --filters Name=group-name,Values=web-sg \
  --query 'SecurityGroups[0].GroupId' --output text)
echo $SG_ID
```

Add inbound rules:

```bash
aws ec2 authorize-security-group-ingress --group-id $SG_ID \
  --ip-permissions '[
    {"IpProtocol":"tcp","FromPort":22,"ToPort":22,
     "IpRanges":[{"CidrIp":"203.0.113.10/32","Description":"Admin SSH"}]},
    {"IpProtocol":"tcp","FromPort":80,"ToPort":80,
     "IpRanges":[{"CidrIp":"0.0.0.0/0","Description":"Public HTTP"}],
     "Ipv6Ranges":[{"CidrIpv6":"::/0","Description":"Public HTTP v6"}]},
    {"IpProtocol":"tcp","FromPort":443,"ToPort":443,
     "IpRanges":[{"CidrIp":"0.0.0.0/0","Description":"Public HTTPS"}],
     "Ipv6Ranges":[{"CidrIpv6":"::/0","Description":"Public HTTPS v6"}]}
  ]'
```

Set outbound rules to allow all, or tailor to your needs:

```bash
aws ec2 authorize-security-group-egress --group-id $SG_ID \
  --ip-permissions '[{"IpProtocol":"-1",
    "IpRanges":[{"CidrIp":"0.0.0.0/0"}],
    "Ipv6Ranges":[{"CidrIpv6":"::/0"}]}]'
```

Attach the Security Group to an existing instance:

```bash
# Get the primary network interface id
eni_id=$(aws ec2 describe-instances --instance-ids i-0123456789abcdef0 \
  --query 'Reservations[0].Instances[0].NetworkInterfaces[0].NetworkInterfaceId' \
  --output text)

# Replace all groups on that ENI with your desired list
aws ec2 modify-network-interface-attribute \
  --network-interface-id "$eni_id" \
  --groups $SG_ID
```

> You can pass multiple group ids to `--groups` if the instance should keep other groups

---

## Part B. Create and associate a Network ACL

Important note. A Network ACL is associated to **subnets**, not directly to the VPC. The association affects all ENIs in that subnet.

### B1. Create a NACL in the Console

1. Open **VPC** in the Console, then **Network ACLs**, then **Create network ACL**
2. Name: `web-subnet-nacl`
3. VPC: select your VPC
4. Create

### B2. Associate the NACL to a subnet

1. In **Network ACLs**, select `web-subnet-nacl`
2. Open the **Subnet associations** tab, choose **Edit subnet associations**
3. Choose the subnet that contains your EC2 instance, then **Save**

### B3. Add inbound rules in the Console

Typical public web server rules. Adjust to your needs.

1. Rule 100, **ALLOW**, Protocol **TCP**, Port range `80`, Source `0.0.0.0/0`, Description `HTTP`
2. Rule 110, **ALLOW**, Protocol **TCP**, Port range `443`, Source `0.0.0.0/0`, Description `HTTPS`
3. Rule 120, **ALLOW**, Protocol **TCP**, Port range `22`, Source `203.0.113.10/32`, Description `SSH admin`
4. Rule 130, **ALLOW**, Protocol **TCP**, Port range `1024-65535`, Source `0.0.0.0/0`, Description `Ephemeral return`
5. Rule 32767, **DENY**, Protocol **All**, Port range `All`, Source `0.0.0.0/0`, Description `Implicit deny catch all`

For IPv6, duplicate rules using `::/0` as Source where needed

### B4. Add outbound rules in the Console

1. Rule 100, **ALLOW**, Protocol **All**, Port range `All`, Destination `0.0.0.0/0`, Description `Outbound all`
2. Rule 32767, **DENY**, Protocol **All**, Port range `All`, Destination `0.0.0.0/0`

You can choose to be more restrictive, for example allow TCP 80 and 443 only, and allow UDP 53 for DNS. Remember that NACL is stateless. If you allow outbound 80 and 443, you must also allow the inbound ephemeral return traffic as shown above

### B5. AWS CLI equivalent for NACL

Create the NACL:

```bash
NACL_ID=$(aws ec2 create-network-acl --vpc-id vpc-1234567890abcdef0 \
  --query 'NetworkAcl.NetworkAclId' --output text)
echo $NACL_ID
```

Associate the NACL with a subnet:

```bash
aws ec2 associate-network-acl --network-acl-id $NACL_ID --subnet-id subnet-0123456789abcdef0
```

Create inbound allow rules:

```bash
# HTTP
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID \
  --ingress --rule-number 100 --protocol tcp \
  --port-range From=80,To=80 --cidr-block 0.0.0.0/0 --rule-action allow

# HTTPS
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID \
  --ingress --rule-number 110 --protocol tcp \
  --port-range From=443,To=443 --cidr-block 0.0.0.0/0 --rule-action allow

# SSH from admin IP
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID \
  --ingress --rule-number 120 --protocol tcp \
  --port-range From=22,To=22 --cidr-block 203.0.113.10/32 --rule-action allow

# Ephemeral return traffic
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID \
  --ingress --rule-number 130 --protocol tcp \
  --port-range From=1024,To=65535 --cidr-block 0.0.0.0/0 --rule-action allow
```

Create outbound rules:

```bash
# Outbound all. You can restrict to specific ports if required
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID \
  --egress --rule-number 100 --protocol -1 \
  --cidr-block 0.0.0.0/0 --rule-action allow
```

> If you tighten outbound to 80, 443, and 53, keep the inbound ephemeral allow rule so responses can return

### B6. Rule numbering tips

* Use gaps like 100, 110, 120, and so on. This leaves space to insert new rules later
* The first matching rule wins. Put specific allows first and a final deny at a high number

---

## Testing and troubleshooting checklist

1. From your workstation, `curl http://<public-ip>` for HTTP and `curl -I https://<public-ip>` for HTTPS
2. If it fails, check in order:

   * Instance state and health checks
   * EC2 instance OS firewall, for example `ufw` or `firewalld`
   * Security Group inbound rules for the relevant ports
   * NACL inbound and outbound rules, including ephemeral return traffic
   * Route Table for the subnet. Public subnet must have a default route to an Internet Gateway
   * If using a load balancer, check its Security Group and the target group health
3. Enable **VPC Flow Logs** to your CloudWatch Logs or S3 bucket. Look for `ACCEPT` or `REJECT` entries that match the failed traffic

---

## Best practices

* Apply least privilege. Keep SSH restricted to your fixed IPs
* Prefer Security Group references over CIDR blocks inside the VPC, for example allow traffic from the ALB Security Group to the instance Security Group
* Use separate Security Groups for different tiers, for example web, app, and database
* Use custom NACLs only when you need subnet wide controls. Do not try to mirror Security Groups at the NACL layer
* Keep descriptive names and rule descriptions. Future you will thank you
* Consider IPv6 early. Mirror IPv4 rules with `::/0` where internet reachability is required

---

## Appendix A. Example Security Group JSON for a web server

```json
{
  "GroupName": "web-sg",
  "Description": "Security Group for public web server",
  "VpcId": "vpc-1234567890abcdef0",
  "IpPermissions": [
    {
      "IpProtocol": "tcp",
      "FromPort": 22,
      "ToPort": 22,
      "IpRanges": [
        { "CidrIp": "203.0.113.10/32", "Description": "Admin SSH" }
      ]
    },
    {
      "IpProtocol": "tcp",
      "FromPort": 80,
      "ToPort": 80,
      "IpRanges": [
        { "CidrIp": "0.0.0.0/0", "Description": "Public HTTP" }
      ],
      "Ipv6Ranges": [
        { "CidrIpv6": "::/0", "Description": "Public HTTP v6" }
      ]
    },
    {
      "IpProtocol": "tcp",
      "FromPort": 443,
      "ToPort": 443,
      "IpRanges": [
        { "CidrIp": "0.0.0.0/0", "Description": "Public HTTPS" }
      ],
      "Ipv6Ranges": [
        { "CidrIpv6": "::/0", "Description": "Public HTTPS v6" }
      ]
    }
  ],
  "IpPermissionsEgress": [
    {
      "IpProtocol": "-1",
      "IpRanges": [ { "CidrIp": "0.0.0.0/0" } ],
      "Ipv6Ranges": [ { "CidrIpv6": "::/0" } ]
    }
  ]
}
```

## Appendix B. Example NACL rule set for a public web subnet

Inbound rules

| Rule  | Action | Protocol | Port range | Source          | Description      |
| ----- | -----: | -------- | ---------- | --------------- | ---------------- |
| 100   |  ALLOW | TCP      | 80         | 0.0.0.0/0       | HTTP             |
| 110   |  ALLOW | TCP      | 443        | 0.0.0.0/0       | HTTPS            |
| 120   |  ALLOW | TCP      | 22         | 203.0.113.10/32 | SSH admin        |
| 130   |  ALLOW | TCP      | 1024-65535 | 0.0.0.0/0       | Ephemeral return |
| 32767 |   DENY | All      | All        | 0.0.0.0/0       | Catch all deny   |

Outbound rules

| Rule  | Action | Protocol | Port range | Destination | Description    |
| ----- | -----: | -------- | ---------- | ----------- | -------------- |
| 100   |  ALLOW | All      | All        | 0.0.0.0/0   | Outbound all   |
| 32767 |   DENY | All      | All        | 0.0.0.0/0   | Catch all deny |

Mirror rules for IPv6 with `::/0` as needed

---

## Final notes

* Security Groups control access at the instance interface level, and they are stateful
* Network ACLs control access at the subnet boundary, and they are stateless
* You often use both. Security Groups for precise access control, NACLs for subnet wide guardrails


