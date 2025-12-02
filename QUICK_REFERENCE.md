# Quick Reference Guide

## Common Commands

### Docker Commands

#### Build Image
```bash
docker build -t ecs-demo-php-simple-app:latest .
```

#### Run Locally
```bash
# Simple run
docker run -d -p 8080:80 --name php-demo ecs-demo-php-simple-app:latest

# With BusyBox sidecar
docker volume create my-vol
docker run -d --name busybox-sidecar -v my-vol:/var/www/my-vol busybox sh -c "while true; do /bin/date > /var/www/my-vol/date; sleep 1; done"
docker run -d -p 8080:80 --name php-demo -v my-vol:/var/www/my-vol ecs-demo-php-simple-app:latest
```

#### Stop and Remove
```bash
docker stop php-demo busybox-sidecar
docker rm php-demo busybox-sidecar
docker volume rm my-vol
```

#### View Logs
```bash
docker logs -f php-demo
```

### AWS ECR Commands

#### Authenticate
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com
```

#### Tag and Push
```bash
docker tag ecs-demo-php-simple-app:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-php-simple-app:latest
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-php-simple-app:latest
```

#### List Images
```bash
aws ecr list-images --repository-name ecs-demo-php-simple-app
```

### AWS ECS Commands

#### Register Task Definition
```bash
aws ecs register-task-definition --cli-input-json file://simple-app-task-def.json
```

#### Create Service
```bash
# Fargate
aws ecs create-service \
  --cluster demo-cluster \
  --service-name php-demo-service \
  --task-definition console-sample-app \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-xxx,subnet-yyy],securityGroups=[sg-xxx],assignPublicIp=ENABLED}"

# EC2 Launch Type
aws ecs create-service \
  --cluster demo-cluster \
  --service-name php-demo-service \
  --task-definition console-sample-app \
  --desired-count 2 \
  --launch-type EC2
```

#### Update Service
```bash
# Scale service
aws ecs update-service --cluster demo-cluster --service php-demo-service --desired-count 4

# Update task definition
aws ecs update-service --cluster demo-cluster --service php-demo-service --task-definition console-sample-app:2 --force-new-deployment
```

#### List Services
```bash
aws ecs list-services --cluster demo-cluster
```

#### Describe Service
```bash
aws ecs describe-services --cluster demo-cluster --services php-demo-service
```

#### List Tasks
```bash
aws ecs list-tasks --cluster demo-cluster --service-name php-demo-service
```

#### Describe Tasks
```bash
aws ecs describe-tasks --cluster demo-cluster --tasks <task-arn>
```

#### Stop Task
```bash
aws ecs stop-task --cluster demo-cluster --task <task-arn>
```

#### Delete Service
```bash
aws ecs update-service --cluster demo-cluster --service php-demo-service --desired-count 0
aws ecs delete-service --cluster demo-cluster --service php-demo-service --force
```

### AWS CloudWatch Commands

#### Tail Logs
```bash
aws logs tail /ecs/console-sample-app --follow
```

#### Create Log Group
```bash
aws logs create-log-group --log-group-name /ecs/console-sample-app
```

#### Get Metrics
```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/ECS \
  --metric-name CPUUtilization \
  --dimensions Name=ServiceName,Value=php-demo-service Name=ClusterName,Value=demo-cluster \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Average
```

### Testing Commands

#### HTTP Tests
```bash
# Basic test
curl http://localhost:8080

# With headers
curl -I http://localhost:8080

# Verbose
curl -v http://localhost:8080
```

#### Load Testing
```bash
# Install Apache Bench
sudo yum install -y httpd-tools

# Run load test
ab -n 100 -c 10 http://localhost:8080/
```

## Environment Variables

### AWS Environment Setup
```bash
export AWS_REGION=us-east-1
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export ECR_REPOSITORY=${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/ecs-demo-php-simple-app
export CLUSTER_NAME=demo-cluster
export SERVICE_NAME=php-demo-service
```

## File Locations

### Application Files
- **Main Application**: `/var/www/html/index.php`
- **Static Assets**: `/var/www/html/assets/`
- **Shared Volume**: `/var/www/my-vol/`
- **Timestamp File**: `/var/www/my-vol/date`

### Log Files
- **Apache Access Log**: `/var/log/apache2/access_log`
- **Apache Error Log**: `/var/log/apache2/error_log`
- **PHP Error Log**: `/var/log/php_errors.log`

### Configuration Files
- **Apache Config**: `/etc/httpd/conf/httpd.conf`
- **PHP Config**: `/etc/php.ini`

## Port Mappings

| Port | Protocol | Purpose |
|------|----------|---------|
| 80 | HTTP | Web application |

## Resource Specifications

### Default Allocations
| Resource | Simple-App | BusyBox | Total |
|----------|-----------|---------|-------|
| CPU Units | 10 | 10 | 20 |
| Memory (MB) | 500 | 500 | 1000 |

### Recommended Production
| Resource | Simple-App | BusyBox | Total |
|----------|-----------|---------|-------|
| CPU Units | 256 | 64 | 320 |
| Memory (MB) | 512 | 128 | 640 |

## Health Check Configuration

### Application Load Balancer
```json
{
  "HealthCheckProtocol": "HTTP",
  "HealthCheckPath": "/",
  "HealthCheckIntervalSeconds": 30,
  "HealthCheckTimeoutSeconds": 5,
  "HealthyThresholdCount": 2,
  "UnhealthyThresholdCount": 3
}
```

### ECS Service
```bash
--health-check-grace-period-seconds 60
```

## IAM Roles

### Task Execution Role ARN
```
arn:aws:iam::<account-id>:role/ecsTaskExecutionRole
```

### Required Policies
- `AmazonECSTaskExecutionRolePolicy`
- Custom policy for ECR access (if needed)

### Task Role ARN (Optional)
```
arn:aws:iam::<account-id>:role/ecsTaskRole
```

## Network Configuration

### Security Group Rules
**Inbound**:
- Type: HTTP
- Protocol: TCP
- Port: 80
- Source: 0.0.0.0/0 (or ALB security group)

**Outbound**:
- Type: All traffic
- Protocol: All
- Port: All
- Destination: 0.0.0.0/0

### VPC Requirements
- Minimum 2 subnets in different availability zones
- Internet Gateway (for public subnets) or NAT Gateway (for private subnets)
- Route table with internet route

## Useful AWS Console URLs

### ECS Console
```
https://console.aws.amazon.com/ecs/home?region=us-east-1#/clusters
```

### ECR Console
```
https://console.aws.amazon.com/ecr/repositories?region=us-east-1
```

### CloudWatch Logs Console
```
https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups
```

### Load Balancers Console
```
https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#LoadBalancers:
```

## Troubleshooting Quick Checks

### Container Won't Start
```bash
# Check task stopped reason
aws ecs describe-tasks --cluster demo-cluster --tasks <task-arn> --query 'tasks[0].stoppedReason'

# Check container logs
aws logs tail /ecs/console-sample-app --follow
```

### Cannot Pull Image
```bash
# Verify ECR repository
aws ecr describe-repositories --repository-names ecs-demo-php-simple-app

# Check execution role
aws iam get-role --role-name ecsTaskExecutionRole
```

### Health Check Failing
```bash
# Check target health
aws elbv2 describe-target-health --target-group-arn <tg-arn>

# Test direct access
curl http://<task-public-ip>:80
```

### High CPU/Memory
```bash
# Check CloudWatch metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/ECS \
  --metric-name CPUUtilization \
  --dimensions Name=ServiceName,Value=php-demo-service \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Average
```

## Version Information

### Application
- **Version**: 1.0.0
- **PHP Version**: 7.2+ (from Amazon Linux 2)
- **Apache Version**: 2.4.x

### Dependencies
- **Bootstrap**: 2.x
- **jQuery**: 1.8.3
- **BusyBox**: latest

## Monitoring Metrics

### Key Metrics to Watch
- `CPUUtilization` - Target: < 75%
- `MemoryUtilization` - Target: < 80%
- `TargetResponseTime` - Target: < 100ms
- `HealthyHostCount` - Target: >= 2
- `UnHealthyHostCount` - Target: 0

### CloudWatch Alarms
```bash
# Create CPU alarm
aws cloudwatch put-metric-alarm \
  --alarm-name ecs-php-high-cpu \
  --alarm-description "Alert when CPU exceeds 75%" \
  --metric-name CPUUtilization \
  --namespace AWS/ECS \
  --statistic Average \
  --period 300 \
  --threshold 75 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2
```

## Cleanup Commands

### Complete Cleanup
```bash
# Stop and delete service
aws ecs update-service --cluster demo-cluster --service php-demo-service --desired-count 0
aws ecs delete-service --cluster demo-cluster --service php-demo-service --force

# Delete load balancer and target group
aws elbv2 delete-load-balancer --load-balancer-arn <alb-arn>
aws elbv2 delete-target-group --target-group-arn <tg-arn>

# Delete cluster
aws ecs delete-cluster --cluster demo-cluster

# Delete ECR repository
aws ecr delete-repository --repository-name ecs-demo-php-simple-app --force

# Delete CloudWatch log group
aws logs delete-log-group --log-group-name /ecs/console-sample-app

# Delete security group
aws ec2 delete-security-group --group-id <sg-id>
```

## Additional Resources

- [README.md](./README.md) - Overview and getting started
- [ARCHITECTURE.md](./ARCHITECTURE.md) - Architecture details
- [DATA_FLOW.md](./DATA_FLOW.md) - Request flow diagrams
- [TECHNICAL_DOCUMENTATION.md](./TECHNICAL_DOCUMENTATION.md) - Technical specifications
- [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) - Deployment instructions
