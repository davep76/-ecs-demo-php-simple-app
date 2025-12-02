# Deployment Guide

## Table of Contents

- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Detailed Deployment Steps](#detailed-deployment-steps)
- [Configuration Options](#configuration-options)
- [Troubleshooting](#troubleshooting)
- [Validation and Testing](#validation-and-testing)

## Prerequisites

### Required Tools and Accounts

#### AWS Account Setup

1. **AWS Account**: Active AWS account with appropriate permissions
2. **AWS CLI**: Version 2.x or later installed and configured
3. **AWS Credentials**: Configure with `aws configure`

**Verify AWS CLI**:
```bash
aws --version
aws sts get-caller-identity
```

#### Docker Environment

1. **Docker Engine**: Version 20.10 or later
2. **Docker Compose** (optional): Version 1.29 or later

**Verify Docker**:
```bash
docker --version
docker info
```

#### IAM Permissions Required

**Minimum Permissions**:
- `ecs:*` - ECS service operations
- `ecr:*` - Container registry access
- `iam:PassRole` - Pass roles to ECS tasks
- `logs:*` - CloudWatch Logs access
- `ec2:*` (for EC2 launch type) or `fargate:*` (for Fargate)

### AWS Resources Prerequisites

Before deployment, ensure the following resources exist:

#### 1. VPC and Networking

```bash
# List available VPCs
aws ec2 describe-vpcs

# List subnets in VPC
aws ec2 describe-subnets --filters "Name=vpc-id,Values=<vpc-id>"
```

**Required**:
- VPC with CIDR block
- At least 2 public or private subnets in different AZs
- Internet Gateway (for public subnets) or NAT Gateway (for private)
- Route tables configured

#### 2. Security Group

```bash
# Create security group for ECS tasks
aws ec2 create-security-group \
  --group-name ecs-demo-php-sg \
  --description "Security group for ECS PHP demo" \
  --vpc-id <vpc-id>

# Allow inbound HTTP traffic
aws ec2 authorize-security-group-ingress \
  --group-id <sg-id> \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0
```

#### 3. ECS Cluster

```bash
# Create ECS cluster
aws ecs create-cluster \
  --cluster-name demo-cluster \
  --capacity-providers FARGATE FARGATE_SPOT \
  --default-capacity-provider-strategy \
    capacityProvider=FARGATE,weight=1,base=1
```

#### 4. ECR Repository

```bash
# Create ECR repository
aws ecr create-repository \
  --repository-name ecs-demo-php-simple-app \
  --image-scanning-configuration scanOnPush=true
```

#### 5. IAM Roles

**Task Execution Role**:
```bash
# Create trust policy file
cat > trust-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ecs-tasks.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

# Create execution role
aws iam create-role \
  --role-name ecsTaskExecutionRole \
  --assume-role-policy-document file://trust-policy.json

# Attach AWS managed policy
aws iam attach-role-policy \
  --role-name ecsTaskExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
```

## Quick Start

### Option 1: Deploy to Fargate (Recommended)

```bash
# 1. Clone the repository
cd /projects/sandbox/-ecs-demo-php-simple-app

# 2. Build Docker image
docker build -t ecs-demo-php-simple-app:latest .

# 3. Authenticate to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  <account-id>.dkr.ecr.us-east-1.amazonaws.com

# 4. Tag image for ECR
docker tag ecs-demo-php-simple-app:latest \
  <account-id>.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-php-simple-app:latest

# 5. Push image to ECR
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-php-simple-app:latest

# 6. Register task definition (update image URI in simple-app-task-def.json)
aws ecs register-task-definition \
  --cli-input-json file://simple-app-task-def.json

# 7. Create ECS service
aws ecs create-service \
  --cluster demo-cluster \
  --service-name php-demo-service \
  --task-definition console-sample-app \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-xxx,subnet-yyy],securityGroups=[sg-xxx],assignPublicIp=ENABLED}"
```

### Option 2: Local Testing with Docker

```bash
# 1. Navigate to project directory
cd /projects/sandbox/-ecs-demo-php-simple-app

# 2. Build image
docker build -t ecs-demo-php-simple-app:dev .

# 3. Create shared volume
docker volume create my-vol

# 4. Run BusyBox container
docker run -d \
  --name busybox-sidecar \
  --volume my-vol:/var/www/my-vol \
  busybox \
  sh -c "while true; do /bin/date > /var/www/my-vol/date; sleep 1; done"

# 5. Run web application
docker run -d \
  --name php-demo \
  --volume my-vol:/var/www/my-vol \
  -p 8080:80 \
  ecs-demo-php-simple-app:dev

# 6. Test application
curl http://localhost:8080

# 7. View logs
docker logs php-demo
docker logs busybox-sidecar

# 8. Cleanup
docker stop php-demo busybox-sidecar
docker rm php-demo busybox-sidecar
docker volume rm my-vol
```

## Detailed Deployment Steps

### Step 1: Prepare Docker Image

#### Build Docker Image

```bash
cd /projects/sandbox/-ecs-demo-php-simple-app

# Build with specific tag
docker build -t ecs-demo-php-simple-app:v1.0.0 .

# Build with build arguments (if behind proxy)
docker build \
  --build-arg http_proxy=http://proxy.example.com:8080 \
  --build-arg https_proxy=http://proxy.example.com:8080 \
  -t ecs-demo-php-simple-app:v1.0.0 .
```

#### Test Image Locally

```bash
# Run container
docker run -d --name test-php -p 8080:80 ecs-demo-php-simple-app:v1.0.0

# Verify it's running
docker ps

# Test HTTP response
curl http://localhost:8080

# Check logs
docker logs test-php

# Cleanup
docker stop test-php && docker rm test-php
```

### Step 2: Push Image to Amazon ECR

#### Authenticate to ECR

```bash
# Get AWS account ID
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGION=us-east-1

# Authenticate Docker to ECR
aws ecr get-login-password --region $REGION | \
  docker login --username AWS --password-stdin \
  ${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com
```

#### Tag and Push Image

```bash
# Tag image for ECR
docker tag ecs-demo-php-simple-app:v1.0.0 \
  ${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com/ecs-demo-php-simple-app:v1.0.0

docker tag ecs-demo-php-simple-app:v1.0.0 \
  ${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com/ecs-demo-php-simple-app:latest

# Push to ECR
docker push ${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com/ecs-demo-php-simple-app:v1.0.0
docker push ${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com/ecs-demo-php-simple-app:latest
```

#### Verify Image in ECR

```bash
# List images in repository
aws ecr list-images \
  --repository-name ecs-demo-php-simple-app \
  --region $REGION

# Describe image details
aws ecr describe-images \
  --repository-name ecs-demo-php-simple-app \
  --region $REGION
```

### Step 3: Update Task Definition

#### Modify Task Definition File

Update `simple-app-task-def.json` to use your ECR image:

```json
{
    "family": "console-sample-app",
    "taskRoleArn": "arn:aws:iam::<account-id>:role/ecsTaskRole",
    "executionRoleArn": "arn:aws:iam::<account-id>:role/ecsTaskExecutionRole",
    "networkMode": "awsvpc",
    "requiresCompatibilities": ["FARGATE"],
    "cpu": "256",
    "memory": "512",
    "volumes": [
        {
            "name": "my-vol",
            "host": {}
        }
    ],
    "containerDefinitions": [
        {
            "name": "simple-app",
            "image": "<account-id>.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-php-simple-app:latest",
            "cpu": 128,
            "memory": 256,
            "portMappings": [
                {
                    "containerPort": 80,
                    "protocol": "tcp"
                }
            ],
            "essential": true,
            "mountPoints": [
                {
                    "sourceVolume": "my-vol",
                    "containerPath": "/var/www/my-vol"
                }
            ],
            "logConfiguration": {
                "logDriver": "awslogs",
                "options": {
                    "awslogs-group": "/ecs/console-sample-app",
                    "awslogs-region": "us-east-1",
                    "awslogs-stream-prefix": "simple-app"
                }
            }
        },
        {
            "name": "busybox",
            "image": "busybox",
            "cpu": 64,
            "memory": 128,
            "essential": false,
            "command": [
                "sh",
                "-c",
                "while true; do /bin/date > /var/www/my-vol/date; sleep 1; done"
            ],
            "volumesFrom": [
                {
                    "sourceContainer": "simple-app"
                }
            ],
            "logConfiguration": {
                "logDriver": "awslogs",
                "options": {
                    "awslogs-group": "/ecs/console-sample-app",
                    "awslogs-region": "us-east-1",
                    "awslogs-stream-prefix": "busybox"
                }
            }
        }
    ]
}
```

#### Create CloudWatch Log Group

```bash
# Create log group for ECS tasks
aws logs create-log-group \
  --log-group-name /ecs/console-sample-app \
  --region $REGION
```

#### Register Task Definition

```bash
# Register new task definition
aws ecs register-task-definition \
  --cli-input-json file://simple-app-task-def.json \
  --region $REGION

# Verify registration
aws ecs describe-task-definition \
  --task-definition console-sample-app \
  --region $REGION
```

### Step 4: Create Application Load Balancer (Optional but Recommended)

#### Create ALB

```bash
# Create application load balancer
aws elbv2 create-load-balancer \
  --name ecs-demo-alb \
  --subnets subnet-xxx subnet-yyy \
  --security-groups sg-xxx \
  --scheme internet-facing \
  --type application \
  --region $REGION

# Get ALB ARN from output
ALB_ARN="<alb-arn>"
```

#### Create Target Group

```bash
# Create target group
aws elbv2 create-target-group \
  --name ecs-demo-tg \
  --protocol HTTP \
  --port 80 \
  --vpc-id vpc-xxx \
  --target-type ip \
  --health-check-path / \
  --health-check-interval-seconds 30 \
  --health-check-timeout-seconds 5 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 3 \
  --region $REGION

# Get target group ARN from output
TG_ARN="<target-group-arn>"
```

#### Create Listener

```bash
# Create HTTP listener
aws elbv2 create-listener \
  --load-balancer-arn $ALB_ARN \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN \
  --region $REGION
```

### Step 5: Create ECS Service

#### Fargate Deployment

```bash
# Create ECS service with Fargate
aws ecs create-service \
  --cluster demo-cluster \
  --service-name php-demo-service \
  --task-definition console-sample-app \
  --desired-count 2 \
  --launch-type FARGATE \
  --platform-version LATEST \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-xxx,subnet-yyy],securityGroups=[sg-xxx],assignPublicIp=ENABLED}" \
  --load-balancers targetGroupArn=$TG_ARN,containerName=simple-app,containerPort=80 \
  --health-check-grace-period-seconds 60 \
  --region $REGION
```

#### EC2 Launch Type Deployment

```bash
# Create ECS service with EC2 launch type
aws ecs create-service \
  --cluster demo-cluster \
  --service-name php-demo-service \
  --task-definition console-sample-app \
  --desired-count 2 \
  --launch-type EC2 \
  --load-balancers targetGroupArn=$TG_ARN,containerName=simple-app,containerPort=80 \
  --health-check-grace-period-seconds 60 \
  --placement-strategy type=spread,field=attribute:ecs.availability-zone \
  --region $REGION
```

### Step 6: Verify Deployment

#### Check Service Status

```bash
# Describe service
aws ecs describe-services \
  --cluster demo-cluster \
  --services php-demo-service \
  --region $REGION

# List tasks
aws ecs list-tasks \
  --cluster demo-cluster \
  --service-name php-demo-service \
  --region $REGION

# Describe tasks
aws ecs describe-tasks \
  --cluster demo-cluster \
  --tasks <task-arn> \
  --region $REGION
```

#### Check Container Health

```bash
# View CloudWatch logs
aws logs tail /ecs/console-sample-app --follow

# Get ALB DNS name
aws elbv2 describe-load-balancers \
  --load-balancer-arns $ALB_ARN \
  --query 'LoadBalancers[0].DNSName' \
  --output text

# Test application
curl http://<alb-dns-name>
```

## Configuration Options

### Scaling Configuration

#### Service Auto Scaling

```bash
# Register scalable target
aws application-autoscaling register-scalable-target \
  --service-namespace ecs \
  --scalable-dimension ecs:service:DesiredCount \
  --resource-id service/demo-cluster/php-demo-service \
  --min-capacity 2 \
  --max-capacity 10 \
  --region $REGION

# Create target tracking scaling policy
aws application-autoscaling put-scaling-policy \
  --service-namespace ecs \
  --scalable-dimension ecs:service:DesiredCount \
  --resource-id service/demo-cluster/php-demo-service \
  --policy-name cpu-target-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration file://scaling-policy.json \
  --region $REGION
```

**scaling-policy.json**:
```json
{
  "TargetValue": 75.0,
  "PredefinedMetricSpecification": {
    "PredefinedMetricType": "ECSServiceAverageCPUUtilization"
  },
  "ScaleOutCooldown": 60,
  "ScaleInCooldown": 60
}
```

### Environment Variables

Add environment variables to task definition:

```json
"environment": [
  {
    "name": "APP_ENV",
    "value": "production"
  },
  {
    "name": "LOG_LEVEL",
    "value": "info"
  },
  {
    "name": "TZ",
    "value": "UTC"
  }
]
```

### Secrets Management

Use AWS Secrets Manager or SSM Parameter Store:

```json
"secrets": [
  {
    "name": "DB_PASSWORD",
    "valueFrom": "arn:aws:secretsmanager:region:account:secret:db-password"
  }
]
```

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: Container Fails to Start

**Symptoms**:
- Task stops immediately after starting
- Error in ECS console: "Essential container exited"

**Diagnosis**:
```bash
# Check task stopped reason
aws ecs describe-tasks \
  --cluster demo-cluster \
  --tasks <task-arn> \
  --query 'tasks[0].stoppedReason'

# Check container logs
aws logs tail /ecs/console-sample-app --follow
```

**Solutions**:
- Verify Docker image exists in ECR
- Check execution role has ECR pull permissions
- Verify Apache starts correctly in Dockerfile CMD

#### Issue 2: Cannot Pull Image from ECR

**Symptoms**:
- Error: "CannotPullContainerError"

**Diagnosis**:
```bash
# Verify ECR repository exists
aws ecr describe-repositories \
  --repository-names ecs-demo-php-simple-app

# Check execution role permissions
aws iam get-role \
  --role-name ecsTaskExecutionRole

aws iam list-attached-role-policies \
  --role-name ecsTaskExecutionRole
```

**Solutions**:
- Attach `AmazonECSTaskExecutionRolePolicy` to execution role
- Verify ECR repository permissions
- Check network connectivity from task subnet

#### Issue 3: Load Balancer Health Checks Failing

**Symptoms**:
- Tasks start but immediately deregistered from target group
- Health check status: "unhealthy"

**Diagnosis**:
```bash
# Check target health
aws elbv2 describe-target-health \
  --target-group-arn $TG_ARN

# Test direct task access
curl http://<task-public-ip>:80
```

**Solutions**:
- Verify security group allows traffic on port 80
- Check health check path is correct (/)
- Increase health check grace period
- Verify container listens on port 80

#### Issue 4: Shared Volume Not Working

**Symptoms**:
- PHP shows error or empty date
- File not found error in logs

**Diagnosis**:
```bash
# Connect to running task (ECS Exec must be enabled)
aws ecs execute-command \
  --cluster demo-cluster \
  --task <task-arn> \
  --container simple-app \
  --interactive \
  --command "/bin/bash"

# Inside container, check file
ls -la /var/www/my-vol/
cat /var/www/my-vol/date
```

**Solutions**:
- Verify volume definition in task definition
- Check mount points are correct
- Ensure BusyBox container is running
- Verify file permissions

#### Issue 5: High CPU or Memory Usage

**Symptoms**:
- Tasks restart frequently
- OutOfMemory errors

**Diagnosis**:
```bash
# Check CloudWatch metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/ECS \
  --metric-name CPUUtilization \
  --dimensions Name=ServiceName,Value=php-demo-service Name=ClusterName,Value=demo-cluster \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Average
```

**Solutions**:
- Increase CPU/memory allocation in task definition
- Optimize application code
- Enable Container Insights for detailed metrics

## Validation and Testing

### Functional Testing

#### Test HTTP Response

```bash
# Get ALB DNS name or task public IP
ENDPOINT="<alb-dns-or-task-ip>"

# Test basic connectivity
curl -I http://$ENDPOINT

# Test full response
curl http://$ENDPOINT

# Test with verbose output
curl -v http://$ENDPOINT
```

#### Verify PHP Functionality

```bash
# Check PHP version is displayed
curl http://$ENDPOINT | grep "PHP version"

# Verify timestamp is updated
curl http://$ENDPOINT | grep "$(date +%Y)"
```

#### Test Shared Volume

```bash
# Request page multiple times and verify timestamp changes
for i in {1..5}; do
  curl -s http://$ENDPOINT | grep -A 2 "container in Amazon ECS"
  sleep 2
done
```

### Performance Testing

#### Basic Load Test

```bash
# Install Apache Bench
sudo yum install -y httpd-tools

# Run load test (100 requests, 10 concurrent)
ab -n 100 -c 10 http://$ENDPOINT/

# Extended load test
ab -n 1000 -c 50 -t 60 http://$ENDPOINT/
```

#### Monitor During Load

```bash
# Watch ECS service metrics in real-time
watch -n 5 'aws ecs describe-services \
  --cluster demo-cluster \
  --services php-demo-service \
  --query "services[0].{Running:runningCount,Desired:desiredCount,Pending:pendingCount}"'
```

### Integration Testing

#### Test High Availability

```bash
# Stop one task to verify service recovers
TASK_ARN=$(aws ecs list-tasks \
  --cluster demo-cluster \
  --service-name php-demo-service \
  --query 'taskArns[0]' \
  --output text)

aws ecs stop-task \
  --cluster demo-cluster \
  --task $TASK_ARN \
  --reason "Testing HA"

# Verify new task starts automatically
watch -n 2 'aws ecs list-tasks \
  --cluster demo-cluster \
  --service-name php-demo-service'
```

#### Test Auto Scaling

```bash
# Generate load to trigger scaling
ab -n 10000 -c 100 http://$ENDPOINT/

# Monitor task count
watch -n 5 'aws ecs describe-services \
  --cluster demo-cluster \
  --services php-demo-service \
  --query "services[0].desiredCount"'
```

### Security Testing

#### Verify IAM Permissions

```bash
# Test task role permissions (should have minimal access)
aws ecs execute-command \
  --cluster demo-cluster \
  --task <task-arn> \
  --container simple-app \
  --interactive \
  --command "aws s3 ls"
# Should fail if task role doesn't have S3 permissions (expected)
```

#### Check Security Group Rules

```bash
# List security group rules
aws ec2 describe-security-groups \
  --group-ids sg-xxx \
  --query 'SecurityGroups[0].IpPermissions'
```

### Logging Verification

```bash
# Verify logs are being sent to CloudWatch
aws logs describe-log-streams \
  --log-group-name /ecs/console-sample-app \
  --order-by LastEventTime \
  --descending

# Tail logs in real-time
aws logs tail /ecs/console-sample-app --follow --format short
```

## Cleanup

### Remove ECS Service and Tasks

```bash
# Update service to 0 tasks
aws ecs update-service \
  --cluster demo-cluster \
  --service php-demo-service \
  --desired-count 0

# Delete service
aws ecs delete-service \
  --cluster demo-cluster \
  --service php-demo-service \
  --force
```

### Remove Load Balancer

```bash
# Delete load balancer
aws elbv2 delete-load-balancer \
  --load-balancer-arn $ALB_ARN

# Delete target group
aws elbv2 delete-target-group \
  --target-group-arn $TG_ARN
```

### Remove Other Resources

```bash
# Delete ECS cluster
aws ecs delete-cluster \
  --cluster demo-cluster

# Delete ECR repository
aws ecr delete-repository \
  --repository-name ecs-demo-php-simple-app \
  --force

# Delete CloudWatch log group
aws logs delete-log-group \
  --log-group-name /ecs/console-sample-app

# Delete security group
aws ec2 delete-security-group \
  --group-id sg-xxx
```

---

## Next Steps

After successful deployment:

1. **Set up CI/CD Pipeline**: Automate builds and deployments
2. **Implement Monitoring**: Configure CloudWatch alarms and dashboards
3. **Enable Container Insights**: Get detailed container metrics
4. **Add HTTPS**: Configure SSL/TLS certificates
5. **Implement Blue/Green Deployments**: Zero-downtime updates

For more information, refer to:
- [ARCHITECTURE.md](./ARCHITECTURE.md) - Architecture overview
- [TECHNICAL_DOCUMENTATION.md](./TECHNICAL_DOCUMENTATION.md) - Technical details
- [DATA_FLOW.md](./DATA_FLOW.md) - Data flow diagrams
