## Certificate via ACM

- Use AWS Certificate Manager (ACM) to request (or import) a public SSL/TLS certificate for your domain. 📄 [ACM docs] :contentReference[oaicite:2]{index=2}  
- When requesting a public certificate, you must validate domain ownership. DNS-validation is recommended (especially when using AWS DNS). 📄 [Guide] :contentReference[oaicite:3]{index=3}  
- After the certificate is “Issued,” note the certificate’s ARN — you’ll plug that into the template parameter `CertificateArn`. The ALB will use it to serve HTTPS traffic. :contentReference[oaicite:4]{index=4}  

## Domain Name & DNS

- Ensure you have a registered domain name (via Route 53 or any registrar).  
- After the stack is deployed and ALB exists, you’ll get the ALB’s DNS name (from template outputs).  
- Go to your DNS provider and create:  
  - If using Route 53: an **Alias (A)** record pointing your domain (or subdomain) to the ALB.  
  - If using external DNS: a **CNAME** record mapping to the ALB DNS name.  
- Wait for DNS propagation; then access your app via `https://your-domain.com`.  

> ⚠️ Reminder: ACM certificates are regional. Ensure the region of the certificate matches the region of your ALB. Also, if you import a third-party certificate (instead of using ACM public), you must manage renewals manually. :contentReference[oaicite:5]{index=5}  
