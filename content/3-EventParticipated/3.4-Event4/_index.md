---
title: "Event 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Summary Report: "Cloud Native & Infrastructure - Kubernetes, Elixir & IaC"

### Event Objectives

- Introduce core technologies in modern cloud-native systems
- Provide knowledge about Kubernetes, DevOps, and Infrastructure as Code
- Share design thinking for resilient and scalable systems
- Help participants better understand how production systems are operated

### Speakers

- **Bao Huynh** - Junior Cloud Native Developer, Endava Vietnam; Founder / Head Lab, ITea Lab
- **Nguyen Ta Minh Triet** - R&D Member at ITea Lab, Swinburne Vietnam; SAP Developer Intern, Bosch GSV
- **Thinh Nguyễn** - FCAJ Cloud Engineer Trainee

### Key Highlights

#### 1. Kubernetes and Amazon EKS

Kubernetes is a container orchestration platform that helps manage application deployment, scaling, self-healing, and load balancing. It can be viewed as an operating layer for modern distributed systems.

Amazon EKS is the managed Kubernetes service on AWS. AWS handles the control plane, including the API server, etcd, and high availability, while users still manage worker nodes and applications through EC2 or Fargate.

Main points:

- EKS reduces Kubernetes setup effort and integrates well with the AWS ecosystem
- Vanilla Kubernetes is still valuable when avoiding vendor lock-in, supporting multi-cloud, or requiring deeper customization
- A typical EKS architecture includes an AWS-managed control plane, worker nodes, VPC networking, and load balancers such as ALB or NLB

Key insight:

- EKS fits teams that want faster deployment and simpler operations
- Vanilla Kubernetes fits systems that need greater flexibility and control
- The important point is not choosing the most popular tool, but choosing the right trade-off for the system

#### 2. Elixir, BEAM, and Fault Tolerance

Elixir is a functional programming language that runs on BEAM, the Erlang virtual machine well known for fault tolerance and concurrency. Its process model uses lightweight processes, no shared memory, and message-based communication.

Main benefits:

- No need for locks in many concurrent scenarios
- Reduced risk of race conditions
- Strong scalability in process-heavy systems

Fault tolerance is built around the "Let it crash" philosophy. Instead of trying to prevent every error with defensive programming, the system is designed to recover automatically when failures happen.

OTP provides important building blocks such as:

- Supervisor trees
- GenServer
- Restart strategies

These mechanisms allow the system to restart failed processes automatically. Elixir also comes with tooling such as Mix, Hex, ExUnit, and Observer, showing a strong connection between development and operations.

Key insight:

- Modern systems should not only try to avoid failure, but should also be designed to recover well from failure
- Elixir follows a resilience-first approach, which differs from the defensive style common in many traditional backends

#### 3. Infrastructure as Code

Infrastructure as Code is the practice of managing infrastructure with code instead of manual configuration. This approach brings automation, reproducibility, and version control to system operations.

Terraform was introduced as a declarative multi-cloud tool with a common structure including:

- `main.tf`
- `variables.tf`
- `outputs.tf`
- `providers.tf`

At a more advanced level, Terraform can be organized with:

- `modules`
- `environment`
- `bootstrap`

The event also covered:

- AWS CloudFormation, the native AWS IaC service based on YAML or JSON
- AWS CDK, which allows infrastructure to be defined in languages such as TypeScript or Python through App, Stack, and Construct
- LocalStack, which simulates AWS locally for testing without significant cloud cost

Key insight:

- The difference between tools is less important than structure and deployment discipline
- CDK is convenient for developers working deeply in the AWS ecosystem
- Terraform is a stronger fit when multi-cloud support and a broader ecosystem are needed

### What Was Learned

#### Technology Mindset

- Gained a clearer view of how cloud-native systems are designed for production
- Recognized the importance of trade-offs when choosing technologies
- Approached system design with a stronger resilience and scalability mindset

#### Technical Knowledge

- Became familiar with Kubernetes and Amazon EKS
- Built a high-level understanding of fault-tolerant systems through Elixir and BEAM
- Understood the role of Infrastructure as Code in infrastructure management
- Gained an overview of how production systems are deployed and operated

#### Applying to Work

- The IaC mindset can be applied to system management and deployment planning
- Container-based deployment and infrastructure organization became easier to understand
- The event provided stronger direction for building scalable systems and DevOps pipelines in the future

### Event Experience

The event provided a clearer perspective on foundational technologies in cloud-native systems such as Kubernetes, EKS, Elixir, and Infrastructure as Code. The content was presented in a way that connected core concepts with real production operations, making the topics easier to relate to in practice.

Some topics, especially fault tolerance on BEAM and the differences between IaC tools, were still quite advanced, so most of the knowledge was absorbed at a general level. Even so, the event helped clarify how modern systems are designed to scale, recover from failure, and support automation in operations.

### Lessons Learned

- There is no single best technology for every case, only the most suitable choice for a given system context
- Modern systems should be designed to tolerate failure and recover automatically
- Infrastructure should be managed as code rather than through manual steps
- DevOps and cloud-native thinking are essential foundations in large-scale systems

### Some Event Photos

![Event photo 1](/images/events/event4_1.jpg)

![Event photo 2](/images/events/event4_2.jpg)

![Event photo 3](/images/events/event4_3.jpg)
