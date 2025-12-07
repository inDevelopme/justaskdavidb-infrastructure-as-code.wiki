## VPC & Subnets  

The template creates a private network (VPC) inside AWS — your own virtual datacenter.  
Inside that VPC there are two types of subnets: public (for internet-facing components) and private (for internal resources like containers). This separation helps isolate internal workloads from direct internet exposure.

## Net Routing (IGW, NAT)  

A public subnet is given an Internet Gateway — letting public-facing components talk to the internet.  
To let private-subnet resources reach the internet (e.g. to pull container images) without being exposed, the template also provisions a NAT Gateway (with Elastic IP), and configures route tables accordingly: public subnets route outbound to IGW; private subnets route outbound to NAT.  

## Security Groups  

Virtual “firewalls” control what traffic is allowed.  
One security group protects the public load balancer (allowing HTTP/HTTPS from anywhere), and another protects the application containers (only allowing traffic from the load balancer).  
This ensures containers are never directly exposed to internet traffic.  

## Load Balancer & Target Group  

An Application Load Balancer (ALB) is created in the public subnets — this acts as the public entry point for your app.  
It uses a **Target Group** to keep track of backend container tasks and a **Listener** (HTTP → HTTPS redirect + HTTPS port) to accept secure traffic.  
The ALB ensures traffic is distributed across healthy containers and handles TLS termination using the certificate from ACM.  

## Compute: ECS + Fargate  

At the compute layer, the template creates:  
- An ECS Cluster  
- A task definition (which declares which container image to run, CPU/memory, port mappings, network mode, etc.)  
- A Fargate service that runs the container(s) inside private subnets — server-less, no EC2 to manage.  

This setup means you don’t manage servers yourself; AWS runs containers for you, behind the scenes.  

## IAM Role  

Finally, an IAM Role is created with minimal permissions for the containers — enough to pull images from registry and write logs. This follows the “least privilege” principle: tasks only get what they need, nothing more.  
