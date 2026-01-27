Collaborative Whiteboard System
===============================

Overview
--------

This repository contains the infrastructure and architectural design for a distributed, real-time **Collaborative Whiteboard Application**. The system is built as a feature-rich web solution allowing multiple users to engage in simultaneous co-editing through freehand drawing, shape insertion, and text annotations.

Architecture
------------

The system leverages a robust **Cloud-Native Architecture** on AWS, designed for high availability, consistency, and low latency.

### Key Components:

-   **Compute**: Orchestrated by **Amazon ECS with AWS Fargate**, providing a serverless container environment that eliminates EC2 management overhead.

-   **Networking**: Isolated within a **Custom VPC** featuring public subnets for the Load Balancer and private subnets for backend services to enhance security.

-   **Data Store**: Utilizes **Amazon ElastiCache for Redis** for session management and real-time state synchronization.

-   **Traffic Management**: An **Application Load Balancer (ALB)** distributes HTTP (Port 80) and WebSocket (Port 8080) traffic across active containers.

* * * * *

Technical Features
------------------

### Real-Time Collaboration

-   **WebSockets**: Facilitates bi-directional communication for instantaneous state updates among connected clients.

-   **Redis Pub/Sub**: Acts as a message broker to broadcast drawing actions and updates across all distributed application instances.

-   **Distributed Locking**: Prevents race conditions during critical updates, such as clearing the board.

### Scalability & Performance

-   **Auto Scaling**: Dynamically adjusts the number of ECS tasks (from 3 up to 20) based on CPU and memory utilization thresholds.

-   **Low Latency**: Services are deployed in a **Multi-AZ** configuration (us-west-2a, us-west-2b) to ensure requests are routed to the nearest healthy endpoint.

-   **In-Memory Processing**: Redis provides millisecond-level data access for session and whiteboard state data.

### Reliability & Consistency

-   **Automatic Failover**: ElastiCache promotes a replica node to primary automatically if the master node fails.

-   **Health Checks**: The ALB regularly monitors container health, ensuring traffic is only routed to functional instances.

-   **Sticky Sessions**: Uses cookie-based stickiness to route clients to the same target, preserving session state.

* * * * *

Infrastructure as Code (IaC)
----------------------------

The entire environment is provisioned using **Terraform**, allowing for version-controlled, automated, and repeatable deployments.

### Core AWS Resources:

-   **IAM Roles**: Implements the principle of least privilege via `ecsexecutionrole` for task execution and Redis access.

-   **Security Groups**: Rigorous ingress/egress policies for specified ports including HTTP, HTTPS, WebSocket, and Redis.

-   **CloudWatch Dashboards**: Real-time visibility into KPIs such as CPU utilization, request counts, and error rates.

* * * * *

Deployment
----------

The application is encapsulated in a **Docker image** (e.g., `lovasoa/wbo:latest`) and deployed via ECS task definitions.

1.  **VPC Setup**: Create subnets and NAT Gateways for secure outbound connectivity.

2.  **Redis Cluster**: Initialize an ElastiCache replication group for high availability.

3.  **ECS Service**: Schedule the desired count of 3 tasks across private subnets.

4.  **ALB Routing**: Configure listeners to direct external traffic to the appropriate target groups.

* * * * *

Future Improvements
-------------------

-   **Security**: Implementation of AWS Secrets Manager for credential rotation and WAF for advanced threat protection.

-   **Resiliency**: Transition to Multi-Region failover using **AWS Global Accelerator** or **Route 53**.

-   **Observability**: Integration of **AWS X-Ray** for distributed tracing and structured JSON logging.
