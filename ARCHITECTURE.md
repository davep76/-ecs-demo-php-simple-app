# Architecture Overview

## Introduction

This document provides a comprehensive overview of the Amazon ECS PHP Simple Demo Application architecture, including the application structure, AWS ECS deployment model, and infrastructure components.

## Application Architecture

### High-Level Architecture

The application is a simple PHP web application designed to demonstrate Amazon ECS (Elastic Container Service) capabilities. It follows a containerized microservices pattern with two containers working together.

```mermaid
graph TB
    subgraph "AWS Cloud"
        subgraph "Amazon ECS Cluster"
            subgraph "ECS Task"
                WebApp[PHP Web Application<br/>Apache/PHP]
                BusyBox[BusyBox Sidecar<br/>Date Generator]
                SharedVol[(Shared Volume<br/>my-vol)]
            end
            ALB[Application Load Balancer]
        end
        ECR[Amazon ECR<br/>Container Registry]
    end
    
    Internet[Internet Users] --> ALB
    ALB --> WebApp
    WebApp -.reads.-> SharedVol
    BusyBox -.writes.-> SharedVol
    ECR -.pulls image.-> WebApp
    ECR -.pulls image.-> BusyBox
    
    style WebApp fill:#ff9900
    style BusyBox fill:#232f3e
    style SharedVol fill:#3b48cc
    style ALB fill:#8c4fff
    style ECR fill:#ff9900
```

### Container Architecture

The application consists of two containers running within a single ECS task:

#### 1. **Primary Container: PHP Web Application**
- **Base Image**: Amazon Linux 2
- **Web Server**: Apache HTTP Server (httpd)
- **Runtime**: PHP
- **Port**: 80 (HTTP)
- **Role**: Essential container serving web content
- **Status**: Essential (task fails if this container stops)

#### 2. **Sidecar Container: BusyBox**
- **Base Image**: BusyBox
- **Purpose**: Continuously writes current timestamp to shared volume
- **Update Frequency**: Every 1 second
- **Role**: Demonstrates inter-container communication via shared volumes
- **Status**: Non-essential (task continues if this container stops)

### Component Relationships

```mermaid
graph LR
    subgraph "ECS Task Definition"
        A[simple-app<br/>Container] 
        B[busybox<br/>Container]
        C[Shared Volume<br/>my-vol]
    end
    
    A -->|mounts| C
    B -->|writes to| C
    A -->|reads from| C
    
    style A fill:#ff9900
    style B fill:#232f3e
    style C fill:#3b48cc
```

## AWS ECS Deployment Model

### Task Definition Structure

The application uses an ECS Task Definition (`simple-app-task-def.json`) that defines:

1. **Task Family**: `console-sample-app`
2. **Volume Configuration**: Shared volume named `my-vol`
3. **Container Definitions**: Two containers with specific resource allocations
4. **Networking**: Port 80 exposed for HTTP traffic

### Resource Allocation

| Resource | Simple-App Container | BusyBox Container |
|----------|---------------------|-------------------|
| CPU Units | 10 | 10 |
| Memory (MB) | 500 | 500 |
| Essential | Yes | No |
| Port Mapping | 80:80 | N/A |

### Volume Configuration

**Shared Volume**: `my-vol`
- **Type**: Host volume (uses the host's filesystem)
- **Mount Point (Web App)**: `/var/www/my-vol`
- **Mount Point (BusyBox)**: Inherited via volumesFrom directive
- **Purpose**: Enable inter-container data sharing

## Infrastructure Components

### 1. **Docker Container**

The Dockerfile defines a containerized environment with:

```
┌─────────────────────────────────┐
│     Amazon Linux 2 Base OS      │
├─────────────────────────────────┤
│   Apache HTTP Server (httpd)    │
├─────────────────────────────────┤
│         PHP Runtime             │
├─────────────────────────────────┤
│    Application Code (/src)      │
├─────────────────────────────────┤
│  Static Assets (css/js/images)  │
└─────────────────────────────────┘
```

### 2. **Amazon ECS Service**

- **Deployment Type**: Managed container orchestration
- **Task Placement**: Configurable across ECS cluster
- **Service Discovery**: Via load balancer or direct task IP
- **Scaling**: Supports horizontal scaling via ECS service

### 3. **Networking**

```mermaid
graph TD
    Internet[Internet] -->|HTTP:80| LB[Load Balancer]
    LB -->|forwards to| TaskIP[ECS Task IP:80]
    TaskIP --> Apache[Apache Server]
    Apache --> PHP[PHP Application]
    
    style Internet fill:#e7e7e7
    style LB fill:#8c4fff
    style TaskIP fill:#ff9900
    style Apache fill:#232f3e
    style PHP fill:#3b48cc
```

**Network Flow**:
1. External traffic reaches the load balancer on port 80
2. Load balancer forwards to ECS task's exposed port 80
3. Apache handles the HTTP request
4. PHP processes the application logic
5. Response returns through the same path

### 4. **Container Registry**

- **Registry**: Amazon ECR (Elastic Container Registry)
- **Image Name**: `amazon/amazon-ecs-sample`
- **Purpose**: Store and version control container images
- **Access**: IAM-based authentication for pulling images

## Deployment Topology

### Standard ECS Deployment

```mermaid
graph TB
    subgraph "AWS Region"
        subgraph "VPC"
            subgraph "Public Subnet AZ1"
                ECS1[ECS Container Instance 1]
                Task1[ECS Task]
            end
            subgraph "Public Subnet AZ2"
                ECS2[ECS Container Instance 2]
                Task2[ECS Task]
            end
            ALB[Application Load Balancer]
        end
        ECR[Amazon ECR]
        CW[CloudWatch Logs]
    end
    
    ALB --> Task1
    ALB --> Task2
    ECR -.image pull.-> ECS1
    ECR -.image pull.-> ECS2
    Task1 -.logs.-> CW
    Task2 -.logs.-> CW
    
    style ECS1 fill:#ff9900
    style ECS2 fill:#ff9900
    style Task1 fill:#3b48cc
    style Task2 fill:#3b48cc
    style ALB fill:#8c4fff
    style ECR fill:#ff9900
    style CW fill:#ff9900
```

### Deployment Options

The application supports multiple ECS deployment modes:

1. **EC2 Launch Type**
   - Runs on EC2 instances you manage
   - Full control over instance type and configuration
   - Suitable for consistent workloads

2. **Fargate Launch Type**
   - Serverless container deployment
   - AWS manages the infrastructure
   - Pay per task resource usage
   - Ideal for variable workloads

3. **External Launch Type**
   - Run on on-premises infrastructure
   - ECS Anywhere capability
   - Hybrid cloud scenarios

## Security Architecture

### Container Security

```mermaid
graph TD
    subgraph "Security Layers"
        A[IAM Task Role]
        B[IAM Execution Role]
        C[Security Groups]
        D[Container Isolation]
        E[Apache User Permissions]
    end
    
    A -->|runtime permissions| APP[Application]
    B -->|pull image, logs| ECS[ECS Agent]
    C -->|network filtering| APP
    D -->|namespace isolation| APP
    E -->|file system access| APP
    
    style A fill:#ff9900
    style B fill:#ff9900
    style C fill:#8c4fff
    style D fill:#232f3e
    style E fill:#3b48cc
```

### Security Features

1. **Process Isolation**
   - Apache runs as `apache` user (non-root)
   - File ownership restricted to `apache:apache` group
   - Minimizes privilege escalation risks

2. **Network Security**
   - Only port 80 exposed from container
   - Security groups control inbound/outbound traffic
   - VPC isolation for network segmentation

3. **IAM Integration**
   - Task Role: Permissions for application runtime
   - Execution Role: Permissions for ECS agent operations
   - Least privilege principle applied

## Scalability Considerations

### Horizontal Scaling

The architecture supports horizontal scaling through:

1. **ECS Service Auto Scaling**
   - Target tracking based on CPU/Memory
   - Step scaling policies
   - Scheduled scaling

2. **Load Distribution**
   - Application Load Balancer distributes traffic
   - Health checks ensure task availability
   - Multiple availability zones for redundancy

### Vertical Scaling

Resource adjustments available through task definition:
- CPU units allocation
- Memory limits
- Container-level resource constraints

## Monitoring and Observability

```mermaid
graph LR
    App[Application] -->|stdout/stderr| CW[CloudWatch Logs]
    ECS[ECS Service] -->|metrics| CWM[CloudWatch Metrics]
    ALB[Load Balancer] -->|access logs| S3[S3 Bucket]
    
    CW --> Dashboard[CloudWatch Dashboard]
    CWM --> Dashboard
    CW --> Alarms[CloudWatch Alarms]
    CWM --> Alarms
    
    style App fill:#ff9900
    style CW fill:#ff9900
    style CWM fill:#ff9900
    style Dashboard fill:#3b48cc
    style Alarms fill:#8c4fff
```

### Monitoring Components

1. **Container Logs**: Apache access/error logs sent to CloudWatch Logs
2. **ECS Metrics**: CPU, memory, network utilization
3. **Load Balancer Metrics**: Request count, latency, HTTP status codes
4. **Custom Metrics**: Application-specific metrics via CloudWatch API

## Design Patterns

### Sidecar Pattern

The application demonstrates the **sidecar pattern**:
- Primary container handles main application logic
- Sidecar container provides supporting functionality
- Shared volume enables inter-container communication
- Decouples concerns for better maintainability

### Benefits of This Architecture

1. **Portability**: Container runs anywhere Docker is supported
2. **Isolation**: Application dependencies packaged within container
3. **Scalability**: Easy to scale horizontally with ECS
4. **Maintainability**: Clear separation of concerns
5. **Observability**: Integrated with AWS monitoring services
6. **Reliability**: ECS ensures desired task count is maintained

## Future Considerations

### Potential Enhancements

1. **HTTPS Support**: Add SSL/TLS termination at load balancer or container
2. **Database Integration**: Connect to RDS or DynamoDB for persistent data
3. **Caching Layer**: Add ElastiCache for improved performance
4. **CI/CD Pipeline**: Automated build and deployment with CodePipeline
5. **Service Mesh**: Implement AWS App Mesh for advanced traffic management
6. **Secrets Management**: Use AWS Secrets Manager or Parameter Store

### Migration Paths

- **From EC2 to Fargate**: Simplified infrastructure management
- **To EKS**: Migration to Kubernetes for advanced orchestration
- **Multi-Region**: Deploy across regions for global availability
