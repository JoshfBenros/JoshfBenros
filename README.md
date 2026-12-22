# Joshua Benros

I work in IT support at Brown University Health, where I help hospital staff resolve workstation and connectivity issues. Outside of work, I build and test cloud infrastructure and remote access systems in my own labs.

I hold CompTIA A+ and Security+ certifications and I’m studying for the AWS Certified Solutions Architect – Associate exam.

## Featured projects

### [AWS Time Service](https://github.com/JoshfBenros/aws-time-service)

I deployed a Flask application on Amazon EC2 across two Availability Zones. During setup, Auto Scaling kept replacing instances that passed EC2 status checks but failed the load balancer’s health checks. I traced the problem to a network setting in the launch template.

After fixing it, I deliberately terminated an instance to test recovery. The service stayed available while Auto Scaling launched a replacement.

[Architecture](https://github.com/JoshfBenros/aws-time-service#architecture) · [Recovery test and troubleshooting](https://github.com/JoshfBenros/aws-time-service#validation-and-troubleshooting)

### [Secure Home Remote Access](https://github.com/JoshfBenros/secure-home-remote-access)

I wanted to wake and manage my Windows workstation from my Mac without exposing remote access ports to the internet. I set up a dedicated Windows gateway using Tailscale, OpenSSH, RustDesk, and Wake-on-LAN.

I verified that SSH accepted my key and rejected password logins, then rebooted the gateway to confirm I could still connect remotely.

[Network design](https://github.com/JoshfBenros/secure-home-remote-access/blob/main/docs/architecture.md) · [Troubleshooting notes](https://github.com/JoshfBenros/secure-home-remote-access/blob/main/docs/troubleshooting.md)

## What I’m learning

I’m exploring how AWS services work together in event-driven applications. One question I want to test in my next lab is how to have Lambda process a CSV uploaded to S3 without triggering another run when it saves the report.
