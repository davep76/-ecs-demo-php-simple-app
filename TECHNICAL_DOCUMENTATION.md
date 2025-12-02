# Technical Documentation

## Table of Contents

- [Application Components](#application-components)
- [Deployment Architecture](#deployment-architecture)
- [Configuration and Environment Setup](#configuration-and-environment-setup)
- [Key Features and Functionality](#key-features-and-functionality)
- [Dependencies and External Integrations](#dependencies-and-external-integrations)

## Application Components

### Overview

The Amazon ECS PHP Simple Demo Application consists of several key components that work together to deliver a functional web application demonstrating containerized deployment on AWS.

### Component Breakdown

#### 1. Web Application Container (simple-app)

**Purpose**: Primary application container serving PHP web content

**Technology Stack**:
- **Base OS**: Amazon Linux 2
- **Web Server**: Apache HTTP Server (httpd)
- **Runtime**: PHP
- **Port**: 80 (HTTP)

**Key Files**:
- `src/index.php` - Main application entry point
- `src/assets/css/` - Styling resources (Bootstrap CSS)
- `src/assets/js/` - Client-side scripts (Bootstrap JS)

**Responsibilities**:
- Serve HTTP requests on port 80
- Execute PHP code to generate dynamic content
- Read timestamp data from shared volume
- Display application status and PHP version
- Serve static assets (CSS, JavaScript)

**Container Configuration**:
```json
{
  "name": "simple-app",
  "image": "amazon/amazon-ecs-sample",
  "cpu": 10,
  "memory": 500,
  "portMappings": [{"containerPort": 80, "hostPort": 80}],
  "essential": true
}
```

#### 2. BusyBox Sidecar Container

**Purpose**: Demonstrates inter-container communication via shared volumes

**Technology Stack**:
- **Base Image**: BusyBox (minimal Linux distribution)
- **Shell**: sh (Bourne shell)
- **Commands**: date, echo, sleep

**Responsibilities**:
- Continuously generate current timestamp
- Write timestamp to shared volume every second
- Provide real-time data to web application
- Demonstrate non-essential container behavior

**Container Configuration**:
```json
{
  "name": "busybox",
  "image": "busybox",
  "cpu": 10,
  "memory": 500,
  "essential": false,
  "command": ["/bin/sh -c \"while true; do /bin/date > /var/www/my-vol/date; sleep 1; done\""]
}
```

#### 3. Shared Volume Component

**Purpose**: Enable data sharing between containers

**Configuration**:
- **Name**: `my-vol`
- **Type**: Host volume
- **Mount Point (Web App)**: `/var/www/my-vol`
- **Mount Point (BusyBox)**: Inherited via `volumesFrom` directive

**Data Flow**:
```
BusyBox Container → Write timestamp → Shared Volume → Read timestamp → PHP Application
```

### Component Interaction Diagram

```mermaid
graph TD
    subgraph "Application Layer"
        PHP[PHP Application<br/>index.php]
        Apache[Apache HTTP Server]
    end
    
    subgraph "Data Layer"
        Volume[Shared Volume<br/>my-vol]
        DateFile[date file]
    end
    
    subgraph "Support Layer"
        BusyBox[BusyBox Sidecar]
        DateCmd[date command]
    end
    
    subgraph "Infrastructure Layer"
        ECS[ECS Task Definition]
        Docker[Docker Runtime]
    end
    
    Apache --> PHP
    PHP -->|reads| DateFile
    DateFile -->|stored in| Volume
    DateCmd -->|generates| BusyBox
    BusyBox -->|writes| DateFile
    
    ECS -->|orchestrates| Apache
    ECS -->|orchestrates| BusyBox
    Docker -->|manages| Volume
    
    style PHP fill:#ff9900
    style Apache fill:#232f3e
    style Volume fill:#3b48cc
    style BusyBox fill:#232f3e
    style ECS fill:#8c4fff
```

## Deployment Architecture

### Infrastructure Requirements

#### Minimum Requirements

**AWS Resources**:
- ECS Cluster (EC2 or Fargate launch type)
- Container instances (for EC2 launch type) or Fargate capacity
- Application Load Balancer (optional but recommended)
- VPC with public/private subnets
- Security groups for network access control
- IAM roles for ECS task execution and task runtime

**Resource Specifications**:
- **CPU**: 20 CPU units total (10 per container)
- **Memory**: 1000 MB total (500 MB per container)
- **Storage**: Minimal (< 1 GB for application code)
- **Network**: Internet access for image pulling and external assets

#### Recommended Production Configuration

**ECS Service Configuration**:
- **Desired Count**: 2+ tasks for high availability
- **Deployment Type**: Rolling update
- **Health Check**: HTTP GET / (expected 200 OK)
- **Health Check Grace Period**: 30 seconds

**Load Balancer Configuration**:
- **Type**: Application Load Balancer (ALB)
- **Listeners**: HTTP:80
- **Target Group**: ECS tasks on port 80
- **Health Check Path**: `/`
- **Health Check Interval**: 30 seconds

**Network Configuration**:
- **VPC**: Isolated VPC with public and private subnets
- **Subnets**: Multi-AZ deployment (minimum 2 availability zones)
- **Security Group**: Allow inbound port 80 from load balancer
- **NAT Gateway**: For private subnet internet access (optional)

### Deployment Options

#### Option 1: EC2 Launch Type

**Characteristics**:
- Run on EC2 instances you provision and manage
- More control over instance configuration
- Cost-effective for consistent workloads

**Requirements**:
- EC2 instances with ECS agent installed
- ECS-optimized AMI recommended
- Instance profile with ECS permissions

**Cost Model**: Pay for EC2 instances regardless of task usage

```mermaid
graph TB
    subgraph "EC2 Launch Type"
        subgraph "EC2 Instance"
            Agent[ECS Agent]
            Docker[Docker Engine]
            Task1[Task 1]
            Task2[Task 2]
        end
    end
    
    ECS[ECS Control Plane] -->|schedules| Agent
    Agent -->|manages| Docker
    Docker -->|runs| Task1
    Docker -->|runs| Task2
    
    style ECS fill:#ff9900
    style Agent fill:#232f3e
    style Task1 fill:#3b48cc
    style Task2 fill:#3b48cc
```

#### Option 2: Fargate Launch Type

**Characteristics**:
- Serverless container deployment
- No infrastructure management required
- Automatic scaling and patching

**Requirements**:
- Task definition with Fargate compatibility
- Network mode: awsvpc (required)
- Platform version selection

**Cost Model**: Pay per vCPU and memory per second

```mermaid
graph TB
    subgraph "Fargate Launch Type"
        FargateInfra[AWS Managed Infrastructure]
        Task1[Task 1<br/>Isolated Environment]
        Task2[Task 2<br/>Isolated Environment]
    end
    
    ECS[ECS Control Plane] -->|schedules| FargateInfra
    FargateInfra -->|provisions| Task1
    FargateInfra -->|provisions| Task2
    
    style ECS fill:#ff9900
    style FargateInfra fill:#232f3e
    style Task1 fill:#3b48cc
    style Task2 fill:#3b48cc
```

### Deployment Process

#### Step-by-Step Deployment

```mermaid
flowchart TD
    Start([Start Deployment]) --> Build[Build Docker Image]
    Build --> Tag[Tag Image]
    Tag --> Auth[Authenticate to ECR]
    Auth --> Push[Push to ECR]
    
    Push --> CreateTask[Create/Update Task Definition]
    CreateTask --> CreateService[Create/Update ECS Service]
    CreateService --> Schedule[ECS Schedules Tasks]
    
    Schedule --> Pull[Pull Images from ECR]
    Pull --> StartContainers[Start Containers]
    StartContainers --> HealthCheck{Health Check Pass?}
    
    HealthCheck -->|Yes| Register[Register with Load Balancer]
    HealthCheck -->|No| Retry{Retry < Max?}
    
    Retry -->|Yes| StartContainers
    Retry -->|No| Fail[Deployment Failed]
    
    Register --> Monitor[Monitor Service]
    Monitor --> Success([Deployment Complete])
    
    Fail --> Rollback[Rollback to Previous Version]
    Rollback --> Success
    
    style Start fill:#3b48cc
    style Success fill:#1d8102
    style Fail fill:#d13212
    style HealthCheck fill:#ff9900
```

## Configuration and Environment Setup

### Docker Image Build Configuration

#### Dockerfile Breakdown

**Base Image Selection**:
```dockerfile
FROM amazonlinux:2
```
- Uses Amazon Linux 2 for AWS compatibility
- Lightweight and security-focused
- Regular security updates from AWS

**Dependency Installation**:
```dockerfile
RUN yum install -y \
    curl \
    httpd \
    php \
 && ln -s /usr/sbin/httpd /usr/sbin/apache2
```
- `curl`: HTTP client for testing and downloads
- `httpd`: Apache web server
- `php`: PHP runtime
- Symbolic link for apache2 compatibility

**Application Deployment**:
```dockerfile
RUN rm -rf /var/www/html/* && mkdir -p /var/www/html
ADD src /var/www/html
```
- Clears default web root
- Copies application source code
- Maintains directory structure

**Security Configuration**:
```dockerfile
RUN chown -R apache:apache /var/www
ENV APACHE_RUN_USER apache
ENV APACHE_RUN_GROUP apache
```
- Sets proper file ownership
- Runs Apache as non-root user
- Follows security best practices

**Service Configuration**:
```dockerfile
ENV APACHE_LOG_DIR /var/log/apache2
EXPOSE 80
CMD ["/usr/sbin/apache2", "-D",  "FOREGROUND"]
```
- Configures log directory
- Exposes HTTP port
- Runs Apache in foreground (required for containers)

### Building the Docker Image

**Build Command**:
```bash
docker build -t ecs-demo-php-simple-app:latest .
```

**Build Arguments** (optional):
```bash
docker build \
  --build-arg HTTP_PROXY=http://proxy.example.com:8080 \
  --build-arg HTTPS_PROXY=http://proxy.example.com:8080 \
  -t ecs-demo-php-simple-app:latest .
```

**Tagging for ECR**:
```bash
docker tag ecs-demo-php-simple-app:latest \
  <account-id>.dkr.ecr.<region>.amazonaws.com/ecs-demo-php-simple-app:latest
```

**Push to ECR**:
```bash
aws ecr get-login-password --region <region> | \
  docker login --username AWS --password-stdin \
  <account-id>.dkr.ecr.<region>.amazonaws.com

docker push <account-id>.dkr.ecr.<region>.amazonaws.com/ecs-demo-php-simple-app:latest
```

### ECS Task Definition Configuration

#### Task Definition Parameters

**Family and Revision**:
- **Family**: `console-sample-app`
- **Revision**: Auto-incremented with each update
- **Purpose**: Grouping and versioning task definitions

**Network Mode Options**:
- `bridge`: Default Docker bridge network (EC2 launch type)
- `awsvpc`: Dedicated ENI per task (Fargate required)
- `host`: Use host network namespace

**Task Role vs Execution Role**:

**Task Execution Role** (required):
- Used by ECS agent to pull images
- Access to CloudWatch Logs
- Access to Secrets Manager/Parameter Store
- Pulls from ECR

**Task Role** (optional):
- Used by application containers at runtime
- Access to other AWS services (S3, DynamoDB, etc.)
- Principle of least privilege

#### Volume Configuration

**Host Volume**:
```json
{
  "name": "my-vol",
  "host": {}
}
```
- **Type**: Host volume (empty host path)
- **Behavior**: Uses temporary storage on host
- **Lifecycle**: Deleted when task stops
- **Use Case**: Ephemeral data sharing between containers

**Mount Point Configuration (Web App)**:
```json
{
  "sourceVolume": "my-vol",
  "containerPath": "/var/www/my-vol"
}
```

**VolumesFrom Configuration (BusyBox)**:
```json
{
  "volumesFrom": [
    {
      "sourceContainer": "simple-app"
    }
  ]
}
```
- Inherits all volume mounts from simple-app container
- Simplifies configuration
- Maintains consistency

### Environment Variables

#### Apache Configuration Variables

Set in Dockerfile:
- `APACHE_RUN_USER=apache` - User for Apache process
- `APACHE_RUN_GROUP=apache` - Group for Apache process
- `APACHE_LOG_DIR=/var/log/apache2` - Log file location

#### Custom Environment Variables

Add to task definition for configuration:
```json
"environment": [
  {
    "name": "APP_ENV",
    "value": "production"
  },
  {
    "name": "LOG_LEVEL",
    "value": "info"
  }
]
```

### Local Development Setup

#### Prerequisites

```bash
# Required software
- Docker Engine 20.10+
- Docker Compose (optional)
- Git
- AWS CLI (for ECS deployment)
```

#### Local Build and Run

**Build locally**:
```bash
cd /path/to/-ecs-demo-php-simple-app
docker build -t ecs-demo-php-simple-app:dev .
```

**Run locally**:
```bash
docker run -d \
  --name php-demo \
  -p 8080:80 \
  ecs-demo-php-simple-app:dev
```

**Access application**:
```
http://localhost:8080
```

**View logs**:
```bash
docker logs -f php-demo
```

**Stop and remove**:
```bash
docker stop php-demo
docker rm php-demo
```

#### Local Development with Docker Compose

Create `docker-compose.yml`:
```yaml
version: '3'
services:
  web:
    build: .
    ports:
      - "8080:80"
    volumes:
      - shared-data:/var/www/my-vol
  
  sidecar:
    image: busybox
    command: sh -c "while true; do /bin/date > /var/www/my-vol/date; sleep 1; done"
    volumes:
      - shared-data:/var/www/my-vol

volumes:
  shared-data:
```

Run with Docker Compose:
```bash
docker-compose up -d
docker-compose logs -f
docker-compose down
```

## Key Features and Functionality

### Core Features

#### 1. Dynamic PHP Content Generation

**Feature**: Display real-time server information

**Implementation**:
```php
<?php echo phpversion(); ?>
```

**Benefits**:
- Demonstrates PHP execution
- Shows runtime environment
- Validates PHP installation

#### 2. Inter-Container Communication

**Feature**: Shared volume data exchange

**Mechanism**:
- BusyBox writes timestamp every second
- PHP application reads timestamp on request
- No direct container-to-container networking required

**Benefits**:
- Demonstrates sidecar pattern
- Shows volume mounting
- Illustrates container cooperation

#### 3. Real-Time Data Display

**Feature**: Live timestamp from sidecar container

**Implementation**:
```php
$myfile = fopen("/var/www/my-vol/date", "r") or die("");
echo fread($myfile,filesize("/var/www/my-vol/date"));
fclose($myfile);
```

**Behavior**:
- Reads current timestamp from shared file
- Updates with each page refresh
- Demonstrates file I/O in containerized environment

#### 4. Responsive Web Design

**Feature**: Mobile-friendly interface

**Technology**: Bootstrap 2.x framework
- Responsive grid system
- Mobile-first approach
- Cross-browser compatibility

**Static Assets**:
- `bootstrap.min.css` - Core styling
- `bootstrap-responsive.min.css` - Responsive breakpoints
- `bootstrap.min.js` - Interactive components
- jQuery 1.8.3 - JavaScript library

#### 5. Containerized Deployment

**Feature**: Portable application packaging

**Benefits**:
- Consistent environment across dev/test/prod
- Easy horizontal scaling
- Infrastructure as code
- Version control for entire stack

### Application Workflow

```mermaid
flowchart LR
    User[User Browser] -->|HTTP Request| LB[Load Balancer]
    LB --> Apache[Apache Server]
    Apache --> PHP[PHP Runtime]
    PHP -->|Read| SharedVol[Shared Volume]
    
    BusyBox[BusyBox Container] -->|Write Every 1s| SharedVol
    
    PHP -->|Generate| HTML[HTML Response]
    HTML --> Apache
    Apache --> LB
    LB --> User
    
    style User fill:#3b48cc
    style Apache fill:#232f3e
    style PHP fill:#ff9900
    style SharedVol fill:#8c4fff
    style BusyBox fill:#232f3e
```

### Feature Comparison

| Feature | Development | Production |
|---------|------------|------------|
| Container Count | 2 (simple-app + busybox) | 2 per task |
| Task Count | 1 | 2+ (high availability) |
| Load Balancer | Optional | Required |
| Auto Scaling | No | Yes |
| Health Checks | Basic | Comprehensive |
| Logging | stdout | CloudWatch Logs |
| Monitoring | Manual | CloudWatch Metrics |

## Dependencies and External Integrations

### System Dependencies

#### Operating System Level

**Amazon Linux 2 Packages**:
```
curl - HTTP client tool
httpd - Apache HTTP Server (version 2.4.x)
php - PHP runtime (version depends on AL2 repo)
```

**Installation via yum**:
- Package manager: `yum`
- Repository: Amazon Linux 2 base repositories
- Update mechanism: `yum update`

#### Runtime Dependencies

**Apache HTTP Server**:
- **Version**: 2.4.x (from Amazon Linux 2 repos)
- **Modules**: Core modules only
- **Configuration**: Default configuration with custom CMD
- **User Context**: `apache` user and group

**PHP Runtime**:
- **Version**: 7.2+ (Amazon Linux 2 default)
- **Extensions**: Standard PHP extensions
- **Configuration**: Default php.ini
- **Features Used**:
  - `phpversion()` - Get PHP version
  - `fopen()` - File operations
  - `fread()` - File reading
  - `fclose()` - File handle closing
  - `filesize()` - Get file size

### Frontend Dependencies

#### CSS Frameworks

**Bootstrap 2.x**:
- **Files**:
  - `assets/css/bootstrap.min.css` - Core framework
  - `assets/css/bootstrap-responsive.min.css` - Responsive utilities
- **Purpose**: UI styling and layout
- **License**: Apache License 2.0

#### JavaScript Libraries

**Bootstrap JavaScript**:
- **File**: `assets/js/bootstrap.min.js`
- **Purpose**: Interactive UI components
- **Dependencies**: Requires jQuery

**jQuery**:
- **Version**: 1.8.3
- **Source**: Google CDN (`ajax.googleapis.com`)
- **Purpose**: DOM manipulation and utilities
- **Note**: External dependency (requires internet access)

### AWS Service Integrations

```mermaid
graph TB
    App[PHP Application]
    
    subgraph "Core Services"
        ECS[Amazon ECS]
        ECR[Amazon ECR]
        EC2[Amazon EC2 / Fargate]
    end
    
    subgraph "Networking"
        VPC[Amazon VPC]
        ALB[Application Load Balancer]
        SG[Security Groups]
    end
    
    subgraph "Observability"
        CW[CloudWatch Logs]
        CWM[CloudWatch Metrics]
    end
    
    subgraph "Security"
        IAM[IAM Roles]
    end
    
    App --> ECS
    ECS --> ECR
    ECS --> EC2
    ECS --> CW
    ECS --> CWM
    ECS --> IAM
    
    EC2 --> VPC
    VPC --> ALB
    VPC --> SG
    ALB --> App
    
    style App fill:#ff9900
    style ECS fill:#ff9900
    style ECR fill:#ff9900
    style CW fill:#ff9900
```

#### Amazon ECS (Elastic Container Service)

**Integration Type**: Core orchestration platform

**Usage**:
- Task scheduling and placement
- Service management and scaling
- Health monitoring and replacement
- Load balancer integration

**Required Permissions**:
```json
{
  "Effect": "Allow",
  "Action": [
    "ecs:CreateService",
    "ecs:UpdateService",
    "ecs:DeleteService",
    "ecs:DescribeServices",
    "ecs:RegisterTaskDefinition"
  ],
  "Resource": "*"
}
```

#### Amazon ECR (Elastic Container Registry)

**Integration Type**: Container image storage

**Usage**:
- Store Docker images
- Version control for images
- Image scanning for vulnerabilities
- Image lifecycle policies

**Required Permissions** (Task Execution Role):
```json
{
  "Effect": "Allow",
  "Action": [
    "ecr:GetAuthorizationToken",
    "ecr:BatchCheckLayerAvailability",
    "ecr:GetDownloadUrlForLayer",
    "ecr:BatchGetImage"
  ],
  "Resource": "*"
}
```

#### Amazon CloudWatch

**Integration Type**: Logging and monitoring

**CloudWatch Logs**:
- Container stdout/stderr capture
- Centralized log aggregation
- Log retention policies
- Log insights queries

**CloudWatch Metrics**:
- CPU utilization
- Memory utilization
- Network metrics
- Custom application metrics

**Required Permissions** (Task Execution Role):
```json
{
  "Effect": "Allow",
  "Action": [
    "logs:CreateLogGroup",
    "logs:CreateLogStream",
    "logs:PutLogEvents"
  ],
  "Resource": "*"
}
```

#### Application Load Balancer

**Integration Type**: Traffic distribution

**Usage**:
- HTTP request routing
- Health checking
- SSL/TLS termination (optional)
- Multi-AZ redundancy

**Health Check Configuration**:
```json
{
  "HealthCheckProtocol": "HTTP",
  "HealthCheckPath": "/",
  "HealthCheckIntervalSeconds": 30,
  "HealthyThresholdCount": 2,
  "UnhealthyThresholdCount": 3
}
```

#### IAM (Identity and Access Management)

**Integration Type**: Access control

**Task Execution Role**: Required for ECS operations
**Task Role**: Optional for application AWS API access

**Trust Relationship**:
```json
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
```

### External Dependencies

#### Content Delivery Networks

**Google CDN**:
- **URL**: `ajax.googleapis.com`
- **Resource**: jQuery 1.8.3
- **Fallback**: None (application requires internet access)

**Consideration**: For air-gapped or restricted environments, jQuery should be vendored locally.

#### Container Images

**Amazon Linux 2**:
- **Source**: Docker Hub or Amazon ECR Public
- **Image**: `amazonlinux:2`
- **Updates**: Regular security patches

**BusyBox**:
- **Source**: Docker Hub
- **Image**: `busybox:latest`
- **Size**: ~1-2 MB (minimal footprint)

### Dependency Management

#### Version Pinning

**Recommendation**: Pin specific versions for reproducibility

**Example Dockerfile**:
```dockerfile
FROM amazonlinux:2.0.20230119

RUN yum install -y \
    curl-7.61.1 \
    httpd-2.4.54 \
    php-7.2.34
```

#### Security Updates

**Strategy**:
1. Regular base image updates
2. Automated vulnerability scanning
3. ECR image scanning integration
4. Dependabot or similar tools for tracking

#### Dependency Diagram

```mermaid
graph TD
    App[PHP Application]
    
    subgraph "Runtime Dependencies"
        AL2[Amazon Linux 2]
        Apache[Apache httpd]
        PHP[PHP Runtime]
        Curl[curl]
    end
    
    subgraph "Frontend Dependencies"
        Bootstrap[Bootstrap 2.x]
        jQuery[jQuery 1.8.3]
    end
    
    subgraph "Container Dependencies"
        Docker[Docker Engine]
        BusyBox[BusyBox Image]
    end
    
    subgraph "AWS Dependencies"
        ECS[Amazon ECS]
        ECR[Amazon ECR]
        CW[CloudWatch]
        IAM[IAM]
    end
    
    App --> Apache
    App --> PHP
    Apache --> AL2
    PHP --> AL2
    Curl --> AL2
    
    App --> Bootstrap
    App --> jQuery
    
    App --> Docker
    BusyBox --> Docker
    
    App --> ECS
    ECS --> ECR
    ECS --> CW
    ECS --> IAM
    
    style App fill:#ff9900
    style AL2 fill:#232f3e
    style ECS fill:#ff9900
```

## Best Practices

### Security Best Practices

1. **Use non-root users** ✓ (Apache runs as `apache` user)
2. **Pin dependency versions** for reproducibility
3. **Enable ECR image scanning** for vulnerability detection
4. **Use secrets management** for sensitive data (AWS Secrets Manager)
5. **Implement least privilege IAM** policies
6. **Enable VPC flow logs** for network monitoring

### Performance Best Practices

1. **Use multi-stage builds** to reduce image size
2. **Leverage layer caching** for faster builds
3. **Implement health checks** for reliable deployments
4. **Use CloudWatch Container Insights** for monitoring
5. **Configure auto-scaling** based on metrics

### Operational Best Practices

1. **Implement CI/CD pipelines** for automated deployments
2. **Use infrastructure as code** (CloudFormation, Terraform)
3. **Maintain separate environments** (dev, staging, production)
4. **Implement blue/green deployments** for zero-downtime updates
5. **Regular backup and disaster recovery** planning

---

## Additional Resources

- [Amazon ECS Documentation](https://docs.aws.amazon.com/ecs/)
- [Docker Documentation](https://docs.docker.com/)
- [PHP Documentation](https://www.php.net/docs.php)
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

## Support and Troubleshooting

For common issues and troubleshooting steps, refer to the AWS ECS documentation or contact AWS Support.
