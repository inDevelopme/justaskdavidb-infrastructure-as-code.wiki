# Prerequisites & Core Concepts

Before deploying the stack, it helps to understand a few foundational AWS services and cloud-infrastructure concepts. Even with only AWS Practitioner-level knowledge, these explanations will give you context on why we use them and how they fit together.

### Infrastructure as Code (IaC) & AWS CloudFormation  
- **What is Infrastructure as Code (IaC)?**  
  IaC is the practice of defining your infrastructure — networks, servers, load balancers, permissions — using code (or configuration files) rather than manually clicking around consoles. This treats infrastructure like software: versionable, repeatable, auditable. It reduces human error and supports consistent deployments across environments. :contentReference[oaicite:1]{index=1}  
- **AWS CloudFormation:**  
  This AWS service lets you write a template (in JSON or YAML) that describes your desired infrastructure (VPCs, subnets, compute, load balancers, etc.). When you run the template, CloudFormation provisions everything for you in the right order, and ensures dependencies are handled. It allows creating, updating, or tearing down full stacks reliably. :contentReference[oaicite:2]{index=2}  

Using CloudFormation means you don’t manually create each resource — you declare what you want, and AWS builds it. This reduces complexity especially when your architecture involves many interdependent resources.

---

### AWS Systems Manager / Application Manager (optional but helpful)  
- **AWS Systems Manager** is a collection of AWS tools to help manage, operate, and audit your cloud environment in a unified way. :contentReference[oaicite:5]{index=5}  
- **Application Manager** is a part of Systems Manager that lets you group related resources (e.g. all parts of your web application: VPC, ECS cluster, load balancer, etc.) and view operational/health information for them as a logical unit. If you use CloudFormation + Application Manager, you get both infrastructure-as-code plus a convenient dashboard to monitor and manage your app. :contentReference[oaicite:6]{index=6}  

In short — CloudFormation builds the infra, and Application Manager helps you view & manage it as a living “application” rather than a jumble of services.

---

### Secure HTTPS & Domain Management: AWS Certificate Manager (ACM) + Amazon Route 53 (or other DNS)  
- **ACM (SSL / TLS certificates):** If you want your web application to use HTTPS (strongly recommended), you need an SSL/TLS certificate. ACM lets you request and manage certificates for domains you own, and integrate those certificates with other AWS services like load balancers. :contentReference[oaicite:9]{index=9}  
- **Route 53 (or external DNS):** To use a friendly domain name (e.g. `myapp.example.com`) instead of a raw AWS load balancer DNS, you need DNS — that is, a domain registered and DNS records pointing to your infrastructure. Route 53 is AWS’s DNS service, but you can use other registrars / DNS providers as long as you control DNS records. :contentReference[oaicite:10]{index=10}  

Together, ACM + DNS allow you to serve your application over a proper domain and secure HTTPS connection.

---

### Container Image Registry: Amazon Elastic Container Registry (ECR) or other Docker registry  

To deploy your application as a container (Docker), you need somewhere to store the image. ECR is AWS’s managed container registry. The container image (for example, your Flask-based application) gets pulled from ECR (or any compatible registry) when your tasks start.  

As a prerequisite, you should have built and pushed your container image to a registry so that when AWS spins up the infrastructure, the compute service can retrieve and run your app.


