📌 Overview

This project demonstrates a secure, event-driven AWS serverless architecture that automatically encrypts PDF files uploaded to an S3 bucket and stores the encrypted output in a separate destination bucket.

The system is fully automated using AWS Lambda, S3 event triggers, and Lambda Layers, with CloudWatch monitoring for observability and cost control.

This project was built as part of hands-on AWS practice with a strong focus on:

Security

Serverless design

Event-driven processing

Cloud cost awareness

Production-ready monitoring

**🏗️ Architecture**

User Uploads PDF
        ↓
S3 Source Bucket
        ↓ (ObjectCreated event)
AWS Lambda Function
        ↓
PDF Encryption Logic
(using Lambda Layer)
        ↓
S3 Destination Bucket (Encrypted PDFs)
        ↓
CloudWatch Logs & Metrics
