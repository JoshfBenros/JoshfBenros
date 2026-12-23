# Joshua Benros

I work in IT support at Brown University Health, where I help hospital staff resolve workstation and connectivity issues. Outside of work, I build and test cloud infrastructure and remote access systems in my own labs.

I hold CompTIA A+ and Security+ certifications and I’m studying for the AWS Certified Solutions Architect – Associate exam.

## Featured projects

### [AWS Architecture Labs](https://github.com/JoshfBenros/aws-architecture-labs)

I use diagrams and lab plans to explore how AWS services work together. My university IT ticketing design follows a request from submission to notification and shows what happens if one Availability Zone goes offline.

[Ticketing architecture](https://github.com/JoshfBenros/aws-architecture-labs/tree/main/designs/001-university-ticketing) · [S3 and Lambda lab plan](https://github.com/JoshfBenros/aws-architecture-labs/tree/main/labs/001-s3-lambda-csv)

### [AWS Time Service](https://github.com/JoshfBenros/aws-time-service)

I deployed a Flask app on EC2 across two Availability Zones. I traced failed load balancer health checks to a launch template setting, fixed it, then terminated an instance to verify that Auto Scaling replaced it.

[Request path](https://github.com/JoshfBenros/aws-time-service#request-path) · [Recovery test and troubleshooting](https://github.com/JoshfBenros/aws-time-service/blob/main/docs/validation.md#instance-replacement)

## What I’m learning

I’m exploring how AWS services work together in event-driven applications. One question I want to test in my next lab is how to have Lambda process a CSV uploaded to S3 without triggering another run when it saves the report.
