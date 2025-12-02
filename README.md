# Amazon ECS PHP Simple Demo App

A comprehensive demonstration application showcasing containerized PHP web application deployment on Amazon ECS (Elastic Container Service). This project demonstrates inter-container communication using shared volumes, the sidecar pattern, and AWS container orchestration capabilities.

## Overview

This application consists of two containers working together:
- **PHP Web Application**: Apache-based web server serving dynamic PHP content
- **BusyBox Sidecar**: Utility container writing real-time timestamps to a shared volume

The application demonstrates key containerization concepts including:
- Multi-container task definitions
- Shared volume data exchange
- AWS ECS deployment patterns
- Container orchestration and lifecycle management

## Quick Start

### Local Testing

```bash
# Build the Docker image
docker build -t ecs-demo-php-simple-app:latest .

# Run locally
docker run -d -p 8080:80 ecs-demo-php-simple-app:latest

# Access the application
open http://localhost:8080
```

### Deploy to AWS ECS

For detailed deployment instructions, see the [Deployment Guide](./DEPLOYMENT_GUIDE.md).

Quick deployment steps:
1. Build and push Docker image to Amazon ECR
2. Register ECS task definition
3. Create ECS service with desired task count
4. Configure Application Load Balancer (optional)

Official AWS documentation: [Docker basics](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html)

## Documentation

Comprehensive documentation is available in the following files:

### 📐 [Architecture Overview](./ARCHITECTURE.md)
- High-level application architecture
- AWS ECS deployment model
- Container architecture and relationships
- Infrastructure components
- Security architecture
- Design patterns and best practices

### 🔄 [Data Flow Documentation](./DATA_FLOW.md)
- Request/response flow diagrams
- Data movement patterns
- Component interaction sequences
- Network traffic flow
- Error handling flows
- Performance characteristics

### 📚 [Technical Documentation](./TECHNICAL_DOCUMENTATION.md)
- Application components and responsibilities
- Deployment architecture and options
- Configuration and environment setup
- Key features and functionality
- Dependencies and external integrations
- Best practices and troubleshooting

### 🚀 [Deployment Guide](./DEPLOYMENT_GUIDE.md)
- Prerequisites and requirements
- Step-by-step deployment instructions
- Configuration options
- Troubleshooting common issues
- Validation and testing procedures
- Cleanup instructions

## Key Features

- **Containerized PHP Application**: Fully containerized web application with Apache and PHP
- **Multi-Container Architecture**: Demonstrates sidecar pattern with BusyBox utility container
- **Shared Volume Communication**: Inter-container data exchange via mounted volumes
- **AWS ECS Integration**: Native integration with AWS container orchestration
- **Auto Scaling Support**: Horizontal scaling based on CloudWatch metrics
- **Load Balancer Ready**: Compatible with Application Load Balancer for high availability
- **CloudWatch Integration**: Comprehensive logging and monitoring

## Architecture Diagram

```mermaid
graph TB
    Internet[Internet Users] --> ALB[Application Load Balancer]
    ALB --> ECS[ECS Service]
    
    subgraph "ECS Task"
        WebApp[PHP Web App<br/>Apache + PHP]
        BusyBox[BusyBox Sidecar<br/>Date Generator]
        Volume[(Shared Volume)]
    end
    
    ECS --> WebApp
    ECS --> BusyBox
    WebApp -.reads.-> Volume
    BusyBox -.writes.-> Volume
    
    ECR[Amazon ECR] -.image.-> WebApp
    ECR -.image.-> BusyBox
```

## Technology Stack

- **Base OS**: Amazon Linux 2
- **Web Server**: Apache HTTP Server (httpd)
- **Runtime**: PHP
- **Frontend**: Bootstrap 2.x, jQuery 1.8.3
- **Container Platform**: Docker
- **Orchestration**: Amazon ECS
- **Registry**: Amazon ECR
- **Monitoring**: Amazon CloudWatch

## Project Structure

```
.
├── Dockerfile                      # Container image definition
├── simple-app-task-def.json       # ECS task definition
├── src/
│   ├── index.php                  # Main application file
│   └── assets/                    # Static assets (CSS, JS)
├── README.md                      # This file
├── ARCHITECTURE.md                # Architecture documentation
├── DATA_FLOW.md                   # Data flow diagrams
├── TECHNICAL_DOCUMENTATION.md     # Technical details
├── DEPLOYMENT_GUIDE.md            # Deployment instructions
├── LICENSE                        # License information
└── NOTICE.md                      # Third-party notices
```

## Prerequisites

- **AWS Account**: Active AWS account with ECS permissions
- **Docker**: Version 20.10 or later
- **AWS CLI**: Version 2.x configured with credentials
- **IAM Roles**: ECS task execution and task roles
- **VPC**: VPC with subnets and security groups

For detailed prerequisites, see [Deployment Guide - Prerequisites](./DEPLOYMENT_GUIDE.md#prerequisites).

## Usage

### Building the Container

```bash
# Build with default settings
docker build -t ecs-demo-php-simple-app:latest .

# Build with specific version tag
docker build -t ecs-demo-php-simple-app:v1.0.0 .
```

### Running Locally

```bash
# Run single container (limited functionality)
docker run -d -p 8080:80 --name php-demo ecs-demo-php-simple-app:latest

# Run with BusyBox sidecar (full functionality)
docker volume create my-vol
docker run -d --name busybox-sidecar -v my-vol:/var/www/my-vol busybox sh -c "while true; do /bin/date > /var/www/my-vol/date; sleep 1; done"
docker run -d -p 8080:80 --name php-demo -v my-vol:/var/www/my-vol ecs-demo-php-simple-app:latest
```

### Deploying to ECS

See the complete [Deployment Guide](./DEPLOYMENT_GUIDE.md) for detailed instructions.

## Configuration

### Environment Variables

Configure the application using environment variables in the task definition:

```json
"environment": [
  {"name": "APP_ENV", "value": "production"},
  {"name": "LOG_LEVEL", "value": "info"},
  {"name": "TZ", "value": "UTC"}
]
```

### Resource Allocation

Default resource allocation per container:
- **CPU**: 10 units per container (20 total)
- **Memory**: 500 MB per container (1000 MB total)

Adjust in task definition for production workloads.

## Monitoring and Logging

### CloudWatch Logs

Logs are automatically sent to CloudWatch Logs:
```bash
aws logs tail /ecs/console-sample-app --follow
```

### CloudWatch Metrics

Monitor key metrics:
- CPU Utilization
- Memory Utilization
- Network I/O
- Task count

### Container Insights

Enable Container Insights for detailed performance metrics:
```bash
aws ecs update-cluster-settings --cluster demo-cluster --settings name=containerInsights,value=enabled
```

## Troubleshooting

Common issues and solutions:

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| Container won't start | Image pull error | Check ECR permissions and repository |
| Health check failing | Security group rules | Allow inbound traffic on port 80 |
| High memory usage | Resource limits | Increase memory allocation |
| Shared volume not working | Volume configuration | Verify mount points in task definition |

For detailed troubleshooting, see [Deployment Guide - Troubleshooting](./DEPLOYMENT_GUIDE.md#troubleshooting).

## Security

### Best Practices Implemented

- ✅ Non-root user execution (Apache runs as `apache` user)
- ✅ Minimal base image (Amazon Linux 2)
- ✅ No hardcoded credentials
- ✅ IAM role-based permissions
- ✅ Security group network isolation
- ✅ ECR image scanning enabled

### Security Recommendations

- Enable VPC Flow Logs for network monitoring
- Use AWS Secrets Manager for sensitive data
- Implement least privilege IAM policies
- Enable CloudTrail for audit logging
- Regular security patches and updates

## Performance

### Typical Response Times

- **Cold Start**: 100-200ms
- **Warm Request**: 40-100ms
- **Static Assets**: < 50ms (with caching)

### Scalability

The application supports:
- **Horizontal Scaling**: Add more ECS tasks
- **Auto Scaling**: Based on CPU/Memory metrics
- **Multi-AZ Deployment**: High availability across zones
- **Load Balancing**: Distribute traffic across tasks

## Contributing

This is a demonstration application. For contributions or issues, please follow AWS community guidelines.

## License

This library is licensed under the MIT-0 License. See the [LICENSE](./LICENSE) file.

## Additional Resources

- [Amazon ECS Documentation](https://docs.aws.amazon.com/ecs/)
- [Docker Documentation](https://docs.docker.com/)
- [AWS Container Blog](https://aws.amazon.com/blogs/containers/)
- [PHP Documentation](https://www.php.net/docs.php)
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)

## Support

For issues related to:
- **AWS Services**: Contact AWS Support
- **Application Bugs**: Review troubleshooting documentation
- **General Questions**: Refer to AWS ECS documentation

---

**Note**: This is a demonstration application for learning purposes. For production use, implement additional security hardening, monitoring, and operational best practices as outlined in the [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/).
