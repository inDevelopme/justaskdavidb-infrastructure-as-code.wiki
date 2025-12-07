# Prereqs & Concepts

## IaC & CloudFormation  

Infrastructure-as-Code (IaC) is about defining your cloud setup (networks, servers, load balancers, permissions…) via code or configuration — instead of clicking around manually.  
AWS CloudFormation is the AWS service for IaC: you write a YAML/JSON template describing your infrastructure (VPCs, subnets, ECS services, load balancers, etc.), and CloudFormation builds it for you reliably, handling dependencies and ordering. This ensures that deployments are repeatable, versionable, and less error-prone.

## Container Registry  

For container-based apps, you need a registry where your container image lives. Amazon ECR (or another Docker registry) stores your Docker/OCI images. When AWS runs your application (via ECS/Fargate), it pulls the container image from the registry. Using a managed registry eliminates the need to host your own registry servers.

## Management Interface  

While CloudFormation handles provisioning, you can optionally use a management or dashboard layer — e.g. AWS Systems Manager / Application Manager — to register templates and view resources as a logical “application.” This makes it easier to manage, monitor, and operate your infrastructure as a cohesive unit, rather than a set of disparate services.

## Domain & TLS  

If you want users to access your app using a friendly domain (e.g. `myapp.example.com`) and secure it with HTTPS, you need:  
- A domain name (registered somewhere — AWS Route 53 or another registrar / DNS service)  
- A valid SSL/TLS certificate, managed by AWS Certificate Manager (ACM)  

The certificate’s ARN (identifier) is passed into the CloudFormation template so the public load balancer can use it — enabling encrypted HTTPS traffic without manual certificate installation or server maintenance.
