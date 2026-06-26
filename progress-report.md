# WorldSkills Cloud Computing: project report

This report documents key milestones within the Cloud Computing field. Amazon Web Services (AWS) and modern cloud technologies were utilized to design, secure, and deploy a series of cloud-native applications and serverless microservices.

## 1. Infrastructure and web hosting
- **Amazon EC2:** Deployed a virtual machine using the Ubuntu/Linux operating system to act as the primary secure web server for hosting applications.
- **Nginx web server:** Installed and configured Nginx as a high-performance HTTP server and reverse proxy to manage incoming web traffic and route requests to deployed projects.

## 2. DNS management and security
- **Cloudflare:** Linked domains to Cloudflare's global network for DNS management and secure traffic routing.
- **SSL/TLS encryption:** Configured strict HTTPS rules and SSL certificates to encrypt all data in transit.

## 3. Relational database and backend application
- **Amazon Aurora (MySQL):** Provisioned a managed relational database to store application credentials, users, and inventory.
- **Spring Boot:** Developed a Java-based Spring Boot application to implement a secure backend interface between the web server and the Aurora database.

## 4. Serverless architecture and microservices
- **Front-end UI:** Designed a responsive, WorldSkills-themed page containing a data submission form, customized with HTML/CSS.
- **API Gateway:** Configured an endpoint to receive HTTP POST requests from the front end.
- **AWS Lambda:** Developed a serverless microservice using Python 3.12. It acts as a lightweight request router that processes the submitted forms.

## 5. NoSQL database integration
- **Amazon DynamoDB:** Created a NoSQL table to store the records submitted through the form.
- **Data processing:** Used the AWS SDK for Python (boto3) within the Lambda function to parse HTTP payloads and insert new items into DynamoDB, generating a unique UUID for each record.

## 6. Monitoring and observability
- **Amazon CloudWatch:** Enabled monitoring across the EC2 instance, Aurora databases, and Lambda functions.
- **Log management:** Used CloudWatch log streams to track performance and database connections, and to trace API errors.
