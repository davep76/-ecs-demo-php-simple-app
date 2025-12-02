# Data Flow Documentation

## Overview

This document provides detailed information about request/response flows, data movement patterns, and component interactions within the Amazon ECS PHP Simple Demo Application.

## Request Flow Diagrams

### Complete Request-Response Cycle

```mermaid
sequenceDiagram
    participant User as End User
    participant Internet as Internet
    participant ALB as Application Load Balancer
    participant ECS as ECS Service
    participant Apache as Apache Server
    participant PHP as PHP Runtime
    participant FS as File System (my-vol)
    participant BusyBox as BusyBox Container

    Note over BusyBox,FS: Background Process
    loop Every 1 second
        BusyBox->>FS: Write current timestamp to /var/www/my-vol/date
    end

    User->>Internet: HTTP GET request to application URL
    Internet->>ALB: Forward request
    ALB->>ECS: Route to healthy task
    ECS->>Apache: Forward to port 80
    Apache->>Apache: Parse HTTP request
    Apache->>PHP: Execute index.php
    
    PHP->>PHP: Generate HTML header
    PHP->>PHP: Execute phpversion()
    PHP->>FS: Open /var/www/my-vol/date
    FS-->>PHP: Return file handle
    PHP->>FS: Read file contents
    FS-->>PHP: Return timestamp data
    PHP->>PHP: Close file handle
    PHP->>PHP: Generate complete HTML response
    
    PHP-->>Apache: Return rendered HTML
    Apache-->>ECS: HTTP 200 OK with content
    ECS-->>ALB: Forward response
    ALB-->>Internet: Send response
    Internet-->>User: Display webpage
```

### HTTP Request Processing Flow

```mermaid
flowchart TD
    Start([User Request]) --> LB{Load Balancer<br/>Health Check}
    LB -->|Healthy| Route[Route to ECS Task]
    LB -->|Unhealthy| Error1[Return 503 Error]
    
    Route --> Apache[Apache HTTP Server]
    Apache --> Parse[Parse Request Headers]
    Parse --> CheckFile{Request for<br/>index.php?}
    
    CheckFile -->|Yes| PHP[Execute PHP]
    CheckFile -->|No| Static{Static Asset?}
    
    Static -->|CSS/JS| ServeStatic[Serve from /assets]
    Static -->|Not Found| Error2[404 Not Found]
    
    PHP --> PHPExec[PHP Runtime]
    PHPExec --> ReadVol[Read from Shared Volume]
    ReadVol --> FileCheck{File Exists?}
    
    FileCheck -->|Yes| ReadData[Read Timestamp]
    FileCheck -->|No| ShowError[Display Error Message]
    
    ReadData --> Render[Render HTML Template]
    ShowError --> Render
    ServeStatic --> Response
    
    Render --> Response[Build HTTP Response]
    Response --> Return([Return to User])
    Error1 --> Return
    Error2 --> Return
    
    style Start fill:#3b48cc
    style Return fill:#3b48cc
    style PHP fill:#ff9900
    style Apache fill:#232f3e
    style LB fill:#8c4fff
    style Error1 fill:#d13212
    style Error2 fill:#d13212
```

## Data Flow Patterns

### 1. Shared Volume Data Flow

The application demonstrates inter-container communication through a shared volume:

```mermaid
flowchart LR
    subgraph "BusyBox Container"
        DateCmd[/bin/date command]
        Write[Write Operation]
    end
    
    subgraph "Shared Volume: my-vol"
        File[/var/www/my-vol/date]
    end
    
    subgraph "PHP Web App Container"
        Read[Read Operation]
        Display[Display in HTML]
    end
    
    DateCmd -->|generates timestamp| Write
    Write -->|writes every 1s| File
    File -->|reads on request| Read
    Read -->|includes in response| Display
    
    style DateCmd fill:#232f3e
    style Write fill:#ff9900
    style File fill:#3b48cc
    style Read fill:#ff9900
    style Display fill:#8c4fff
```

**Key Characteristics**:
- **Write Frequency**: BusyBox writes every 1 second
- **Read Trigger**: PHP reads only when a user requests the page
- **Data Type**: Plain text timestamp
- **Synchronization**: No locking mechanism (eventual consistency)

### 2. Container Startup Flow

```mermaid
sequenceDiagram
    participant ECR as Amazon ECR
    participant ECS as ECS Agent
    participant Docker as Docker Engine
    participant Apache as Apache Container
    participant BusyBox as BusyBox Container
    participant Volume as Shared Volume

    ECS->>ECR: Pull amazon/amazon-ecs-sample image
    ECR-->>ECS: Return image layers
    ECS->>ECR: Pull busybox image
    ECR-->>ECS: Return image layers
    
    ECS->>Docker: Create shared volume 'my-vol'
    Docker-->>ECS: Volume created
    
    ECS->>Docker: Start simple-app container
    Docker->>Apache: Initialize container
    Apache->>Apache: Install dependencies (httpd, php)
    Apache->>Apache: Copy src files to /var/www/html
    Apache->>Apache: Set apache user permissions
    Apache->>Volume: Mount /var/www/my-vol
    Apache->>Apache: Start Apache server on port 80
    Apache-->>ECS: Container ready (essential)
    
    ECS->>Docker: Start busybox container
    Docker->>BusyBox: Initialize container
    BusyBox->>Volume: Access via volumesFrom
    BusyBox->>BusyBox: Start infinite loop
    loop Every 1 second
        BusyBox->>Volume: Write timestamp to date file
    end
    BusyBox-->>ECS: Container running (non-essential)
    
    ECS->>ECS: Register task as healthy
    ECS->>ALB: Add task to load balancer target group
```

### 3. Static Asset Delivery

```mermaid
flowchart TD
    Request[HTTP Request] --> Type{Request Type}
    
    Type -->|/| IndexPHP[index.php]
    Type -->|/assets/css/*| CSS[CSS Files]
    Type -->|/assets/js/*| JS[JavaScript Files]
    
    IndexPHP --> PHPProcess[PHP Processing]
    CSS --> ApacheServe[Apache Static File Handler]
    JS --> ApacheServe
    
    PHPProcess --> Dynamic[Dynamic Content]
    ApacheServe --> Static[Static Content]
    
    Dynamic --> Cache1[No Cache Headers]
    Static --> Cache2[Browser Cache Enabled]
    
    Cache1 --> Response1[HTTP Response]
    Cache2 --> Response2[HTTP Response]
    
    style Request fill:#3b48cc
    style IndexPHP fill:#ff9900
    style CSS fill:#8c4fff
    style JS fill:#8c4fff
    style Dynamic fill:#ff9900
    style Static fill:#232f3e
```

**Asset Paths**:
- `/assets/css/bootstrap.min.css` - Bootstrap CSS framework
- `/assets/css/bootstrap-responsive.min.css` - Responsive design styles
- `/assets/js/bootstrap.min.js` - Bootstrap JavaScript components
- External: jQuery loaded from Google CDN

## Component Interaction Patterns

### PHP Application Logic Flow

```mermaid
flowchart TD
    Start([Request Received]) --> HTML1[Output HTML Header]
    HTML1 --> Meta[Set Meta Tags & Viewport]
    Meta --> CSS[Load CSS Stylesheets]
    CSS --> Title[Display Page Title]
    
    Title --> Heading[Show Application Heading]
    Heading --> Congrats[Display Success Message]
    Congrats --> ECS[Show ECS Confirmation]
    
    ECS --> PHPVer[Execute phpversion FUNCTION]
    PHPVer --> ShowVer[Display PHP Version]
    
    ShowVer --> FileOp{Open Shared File}
    FileOp -->|Success| ReadFile[Read Timestamp]
    FileOp -->|Failure| Die[Display Empty/Error]
    
    ReadFile --> ShowDate[Display Timestamp]
    Die --> Close
    ShowDate --> Close[Close File Handle]
    
    Close --> Footer[Load JavaScript]
    Footer --> End([Send Response])
    
    style Start fill:#3b48cc
    style PHPVer fill:#ff9900
    style FileOp fill:#8c4fff
    style Die fill:#d13212
    style End fill:#3b48cc
```

### BusyBox Sidecar Logic Flow

```mermaid
flowchart TD
    Start([Container Starts]) --> Init[Initialize Shell Environment]
    Init --> Loop{Infinite Loop}
    
    Loop --> Date[Execute /bin/date]
    Date --> Redirect[Redirect Output to File]
    Redirect --> Write[Write to /var/www/my-vol/date]
    Write --> Sleep[Sleep for 1 second]
    Sleep --> Loop
    
    Loop -.container stopped.-> End([Exit])
    
    style Start fill:#3b48cc
    style Loop fill:#232f3e
    style Write fill:#ff9900
    style End fill:#3b48cc
```

**Command Breakdown**:
```bash
/bin/sh -c "while true; do /bin/date > /var/www/my-vol/date; sleep 1; done"
```

1. **while true**: Creates infinite loop
2. **/bin/date**: Generates current timestamp
3. **> /var/www/my-vol/date**: Redirects output (overwrites file)
4. **sleep 1**: Waits 1 second before next iteration

## Network Traffic Flow

### Inbound Traffic

```mermaid
flowchart TD
    subgraph "Internet"
        User[End User Browser]
    end
    
    subgraph "AWS Cloud"
        subgraph "VPC"
            subgraph "Public Subnet"
                ALB[Application Load Balancer<br/>Port 80]
            end
            
            subgraph "Private/Public Subnet"
                SG[Security Group<br/>Allow Port 80]
                Task[ECS Task]
                
                subgraph "Task Network Namespace"
                    Port80[Port 80]
                    Apache[Apache Process]
                end
            end
        end
    end
    
    User -->|HTTP GET| ALB
    ALB -->|Health Check| SG
    SG -->|Allow| Port80
    Port80 --> Apache
    
    Apache -.response path.-> Port80
    Port80 -.-> SG
    SG -.-> ALB
    ALB -.-> User
    
    style User fill:#3b48cc
    style ALB fill:#8c4fff
    style SG fill:#ff9900
    style Apache fill:#232f3e
```

### Container-to-Container Communication

```mermaid
flowchart LR
    subgraph "Host System"
        subgraph "Simple-App Container"
            ApacheProc[Apache Process]
            PHPProc[PHP Process]
            MountPoint1[/var/www/my-vol]
        end
        
        subgraph "BusyBox Container"
            ShellProc[Shell Process]
            MountPoint2[/var/www/my-vol<br/>via volumesFrom]
        end
        
        subgraph "Volume Layer"
            HostVol[Host Volume: my-vol]
        end
    end
    
    ApacheProc --> PHPProc
    PHPProc -->|read| MountPoint1
    ShellProc -->|write| MountPoint2
    
    MountPoint1 -.mounted.-> HostVol
    MountPoint2 -.mounted.-> HostVol
    
    style ApacheProc fill:#ff9900
    style PHPProc fill:#ff9900
    style ShellProc fill:#232f3e
    style HostVol fill:#3b48cc
```

## Data States and Transitions

### Application State Diagram

```mermaid
stateDiagram-v2
    [*] --> TaskStarting: ECS Schedules Task
    
    TaskStarting --> ImagePulling: Container Creation
    ImagePulling --> ContainerInit: Images Downloaded
    
    ContainerInit --> ApacheStarting: Simple-App Starts
    ContainerInit --> BusyBoxStarting: BusyBox Starts
    
    ApacheStarting --> ApacheRunning: Server Listening on :80
    BusyBoxStarting --> BusyBoxRunning: Loop Writing Timestamp
    
    state ApacheRunning {
        [*] --> Idle
        Idle --> Processing: Request Received
        Processing --> FileRead: Access Shared Volume
        FileRead --> ResponseGen: Render HTML
        ResponseGen --> Idle: Send Response
    }
    
    state BusyBoxRunning {
        [*] --> GenerateDate
        GenerateDate --> WriteFile: Output Timestamp
        WriteFile --> Sleep: Wait 1s
        Sleep --> GenerateDate: Continue Loop
    }
    
    ApacheRunning --> TaskStopping: Container Crash/Stop
    BusyBoxRunning --> BusyBoxStopped: Container Stop
    BusyBoxStopped --> ApacheRunning: Task Continues (non-essential)
    
    TaskStopping --> [*]: Task Terminated
```

### File State Transitions

```mermaid
stateDiagram-v2
    [*] --> NoFile: Volume Created
    
    NoFile --> FileExists: BusyBox First Write
    
    state FileExists {
        [*] --> StaleData
        StaleData --> FreshData: BusyBox Updates (1s)
        FreshData --> StaleData: Time Passes
        
        StaleData --> BeingRead: PHP Opens File
        FreshData --> BeingRead: PHP Opens File
        BeingRead --> StaleData: PHP Closes File
        BeingRead --> FreshData: PHP Closes File
    }
    
    FileExists --> NoFile: Volume Cleared/Unmounted
    NoFile --> [*]: Task Terminated
```

## Performance Characteristics

### Request Latency Breakdown

```mermaid
gantt
    title HTTP Request Processing Timeline
    dateFormat X
    axisFormat %L ms
    
    section Network
    Load Balancer Processing    :0, 5
    
    section Application
    Apache Request Parsing       :5, 8
    PHP Initialization          :8, 15
    
    section Business Logic
    HTML Header Generation      :15, 18
    PHP Version Lookup          :18, 20
    File System Read            :20, 25
    HTML Rendering              :25, 30
    
    section Response
    Apache Response Build       :30, 32
    Network Transmission        :32, 40
```

**Typical Response Times**:
- **Fast Path** (cached): 40-60ms
- **Normal Path**: 60-100ms
- **Slow Path** (cold start): 100-200ms

### Data Volume Estimates

```mermaid
pie title Data Transfer per Request
    "HTML Content" : 2
    "CSS Assets" : 50
    "JavaScript Assets" : 35
    "External jQuery" : 10
    "HTTP Headers" : 3
```

**Approximate Sizes**:
- HTML Response: ~2 KB
- Bootstrap CSS: ~120 KB (combined)
- Bootstrap JS: ~25 KB
- jQuery (CDN): ~90 KB
- **Total First Load**: ~240 KB
- **Total Cached Load**: ~2 KB

## Error Handling Flow

### File Access Error Handling

```mermaid
flowchart TD
    Start[PHP Attempts File Read] --> Open{fopen Success?}
    
    Open -->|Yes| Read[Read File Contents]
    Open -->|No| Die[Execute die Function]
    
    Read --> Close[Close File Handle]
    Close --> Display[Display Timestamp]
    
    Die --> EmptyOutput[Output Empty String]
    EmptyOutput --> Continue[Continue Script]
    
    Display --> Continue
    Continue --> End[Complete Response]
    
    style Open fill:#8c4fff
    style Die fill:#d13212
    style Display fill:#ff9900
    style End fill:#3b48cc
```

### Container Failure Scenarios

```mermaid
flowchart TD
    Running[Task Running] --> Failure{Failure Type}
    
    Failure -->|Apache Crash| Essential[Essential Container Failed]
    Failure -->|BusyBox Crash| NonEssential[Non-Essential Container Failed]
    Failure -->|Both Crash| Essential
    
    Essential --> ECSDetect[ECS Detects Failure]
    ECSDetect --> Restart[Stop Task & Start New Task]
    Restart --> NewTask[New Task Scheduled]
    
    NonEssential --> Continue[Task Continues Running]
    Continue --> Limited[Limited Functionality]
    Limited --> NoDate[Timestamp Not Updated]
    
    NewTask --> Healthy[Task Healthy]
    
    style Essential fill:#d13212
    style NonEssential fill:#ff9900
    style Healthy fill:#1d8102
    style Limited fill:#ff9900
```

## Monitoring Data Flows

### Logging Architecture

```mermaid
flowchart LR
    subgraph "Containers"
        Apache[Apache Logs]
        PHPErr[PHP Errors]
        BusyBox[BusyBox stdout]
    end
    
    subgraph "Log Drivers"
        StdOut[Container stdout/stderr]
    end
    
    subgraph "AWS CloudWatch"
        LogGroup[Log Group]
        LogStream1[simple-app Stream]
        LogStream2[busybox Stream]
    end
    
    subgraph "Monitoring"
        Dashboard[CloudWatch Dashboard]
        Alarms[CloudWatch Alarms]
        Insights[CloudWatch Insights]
    end
    
    Apache --> StdOut
    PHPErr --> StdOut
    BusyBox --> StdOut
    
    StdOut --> LogGroup
    LogGroup --> LogStream1
    LogGroup --> LogStream2
    
    LogStream1 --> Dashboard
    LogStream2 --> Dashboard
    LogStream1 --> Alarms
    LogStream1 --> Insights
    
    style StdOut fill:#ff9900
    style LogGroup fill:#ff9900
    style Dashboard fill:#3b48cc
    style Insights fill:#8c4fff
```

### Metrics Flow

```mermaid
flowchart TD
    subgraph "ECS Task"
        Container[Container Metrics]
    end
    
    subgraph "ECS Service"
        Service[Service Metrics]
    end
    
    subgraph "CloudWatch"
        Namespace[AWS/ECS Namespace]
        CPUMetric[CPUUtilization]
        MemMetric[MemoryUtilization]
        NetMetric[NetworkMetrics]
    end
    
    subgraph "Actions"
        AutoScale[Auto Scaling]
        Alert[Alarms]
        Dashboard[Dashboards]
    end
    
    Container --> Namespace
    Service --> Namespace
    
    Namespace --> CPUMetric
    Namespace --> MemMetric
    Namespace --> NetMetric
    
    CPUMetric --> AutoScale
    MemMetric --> AutoScale
    CPUMetric --> Alert
    MemMetric --> Alert
    
    CPUMetric --> Dashboard
    MemMetric --> Dashboard
    NetMetric --> Dashboard
    
    style Container fill:#ff9900
    style Namespace fill:#ff9900
    style AutoScale fill:#8c4fff
    style Alert fill:#d13212
```

## Summary

The application's data flow demonstrates several key patterns:

1. **Asynchronous Data Generation**: BusyBox continuously writes timestamp data
2. **Synchronous Data Consumption**: PHP reads data only when requested
3. **Shared Volume Pattern**: Enables inter-container communication
4. **Stateless Application**: Each request is independent
5. **Container Orchestration**: ECS manages lifecycle and health

These patterns make the application a good demonstration of containerized microservices architecture on AWS ECS.
