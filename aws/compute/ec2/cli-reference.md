---
tags: [cli]
lastUpdated: 2026-07-08
order: 1
fold: [h3, h4]
published: true
---
# CLI reference

 ```query
  from: notes
  where: [ "difficulty = hard", "words > 50" ]
  group: folder
  sort: words desc
  columns: [title, words, age, difficulty]
  ```

## Instances

### Run

```bash
aws ec2 run-instances \
  --image-id ami-0f8a61b66d1accaee \
  --count 1 \
  --instance-type t3.micro \
  --key-name keypair01 \
  --security-group-ids sg-03c0fce04638e19a3 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-server}]'
```

### List

#### Details

```bash
aws ec2 describe-instances \
  --profile sandbox01 \
  --region eu-west-2
```

#### Filter

```bash
# Get instance public IP address
aws ec2 describe-instances \
  --filters \
    "Name=tag:Name,Values=web-server" \
    "Name=instance-state-name,Values=running" \
  --query 'Reservations[].Instances[].PublicIpAddress' \
  --output text
```

### Stop, start, terminate

```bash
aws ec2 stop-instances --instance-ids i-00e06dafacd558a50
```

```bash
aws ec2 start-instances --instance-ids i-00e06dafacd558a50
```

```bash
aws ec2 terminate-instances --instance-ids i-00e06dafacd558a50
```

> [!note] Stop vs terminate
> Stopping keeps the EBS root volume and private IP; the public IP is released unless an Elastic IP is attached. Terminating deletes the instance, and instance store data is gone with it.

### Disable stop protection

```bash
aws ec2 modify-instance-attribute \
  --disable-api-stop \
  --instance-id i-00e06dafacd558a50
```

## Key pairs

### Create
```bash
aws ec2 create-key-pair --key-name keypair01 --query "KeyMaterial" --output text > keypair01.pem
```

### Delete
```bash
aws ec2 delete-key-pair --key-name keypair01
```

## Security group

### Create

```bash
aws ec2 create-security-group \
  --group-name web-server-sg \
  --description "Web server security group"
```

### Delete

```bash
aws ec2 delete-security-group --group-id sg-03c0fce04638e19a3
```

### Permit ingress

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-03c0fce04638e19a3 \
  --protocol all \
  --port all \
  --cidr 0.0.0.0/0
```

## AMIs

### Find an AMI

```bash
❯ aws ec2 describe-images \
  --owners 792107900819 \
  --filters \
    "Name=name,Values=Rocky-10-EC2-Base-10.*.*" \
    "Name=architecture,Values=x86_64" \
    "Name=state,Values=available" \
  --query 'sort_by(Images, &CreationDate)[-1].[ImageId,Name,CreationDate]' \
  --region eu-west-2
```
#### output
```json
[
    "ami-052fe614eb3ddbc05",
    "Rocky-10-EC2-Base-10.1-20251116.0.x86_64",
    "2025-12-03T14:52:14.000Z"
]
```

## EBS volumes

### Create

```bash
aws ec2 create-volume \
  --size 80 \
  --type gp3 \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=my-volume}]'
```
