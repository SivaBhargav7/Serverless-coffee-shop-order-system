☕ Coffee Ordering System – AWS Serverless Application
📖 Overview

<img width="1920" height="1080" alt="Screenshot (261)" src="https://github.com/user-attachments/assets/dfaa229d-1d42-487f-a560-6c979a12ca5e" />



The Coffee Ordering System is a fully serverless application built using AWS Cloud Services.
It enables users to place coffee orders through a web interface that connects to a secure API, processes the order asynchronously, stores it in a DynamoDB table, and sends an email confirmation via AWS SES.

This project demonstrates end-to-end cloud automation using API Gateway, SQS, Lambda, DynamoDB, and SES, following a decoupled and event-driven architecture.

🚀 Architecture Overview

Workflow:

A customer places an order via the web form (hosted on Amazon S3).

The frontend calls the API Gateway (HTTP/REST API) endpoint.

The API Gateway sends order details to an Amazon SQS Queue.

The AWS Lambda function is triggered by the SQS message.

The Lambda function:

Parses the message.

Stores order details in DynamoDB.

Sends a confirmation email to the customer using AWS SES.

The system is fully serverless, highly available, and auto-scales automatically.

🧱 AWS Services Used
Service	Purpose
Amazon S3	Hosts the static frontend (HTML, CSS, JS).
Amazon API Gateway	Exposes REST API endpoints for order submission.
Amazon SQS	Decouples API and Lambda for reliable message delivery.
AWS Lambda	Processes SQS messages, saves data to DynamoDB, and triggers SES.
Amazon DynamoDB	Stores coffee order details (customer name, type, quantity, etc.).
Amazon SES	Sends order confirmation emails to customers.
IAM	Manages permissions for API Gateway, Lambda, and SES.

⚙️ Lambda Function (Summary)

The Lambda function:

Retrieves the SQS message.

Extracts order details (customerName, email, coffeeType, quantity).

Inserts them into the DynamoDB table CoffeeOrders.

Sends a confirmation email using AWS SES.

DynamoDB Table Schema:
Attribute	Type	Description
OrderId	String (Primary Key)	Unique order identifier
CustomerName	String	Name of the customer
Email	String	Customer’s email address
CoffeeType	String	Ordered coffee type
Quantity	Number	Number of cups ordered
OrderTime	String	Timestamp of order
🛠️ Setup and Deployment
1. Frontend (S3 Hosting)

Create an S3 bucket (e.g., coffee-order-frontend).

Enable Static Website Hosting.

Upload the files from the frontend/ folder.

Set public access and add the API Gateway endpoint URL in your script.js.

2. Backend Setup

Create DynamoDB Table

Table name: CoffeeOrders

Primary key: OrderId (String)

Create SQS Queue

Queue name: CoffeeOrderQueue

Create Lambda Function

Runtime: Python 3.9+

Upload coffee_order_handler.py

Set environment variables if needed.

Add IAM Role with:

dynamodb:PutItem

ses:SendEmail

sqs:ReceiveMessage

sqs:DeleteMessage

Create API Gateway (HTTP or REST API)

Method: POST /order

Integration target: SQS Queue (via AWS service integration)

Enable CORS for frontend access.

Verify SES Email

Verify your sender email (e.g., sivabhargav7256@gmail.com).

(Optional) Move out of sandbox mode for production sending.

📬 Example API Request

POST https://<api-id>.execute-api.ap-southeast-2.amazonaws.com/order

Request Body:

{
  "customerName": "Siva Bhargav",
  "email": "sivabhargav7256@gmail.com",
  "coffeeType": "Cappuccino",
  "quantity": 2
}


Response:

{
  "message": "Order received successfully!"
}

✅ Lambda Sample Output (CloudWatch Logs)
✅ Order processed and email sent to sivabhargav7256@gmail.com

🔒 IAM Permissions Required

Attach the following permissions to your Lambda execution role:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["dynamodb:PutItem"],
      "Resource": "arn:aws:dynamodb:ap-southeast-2:471112731755:table/CoffeeOrders"
    },
    {
      "Effect": "Allow",
      "Action": ["ses:SendEmail", "ses:SendRawEmail"],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage"],
      "Resource": "*"
    }
  ]
}

📊 Key Features

🧩 Fully Serverless Architecture

⚡ Event-driven message processing

☁️ Highly Scalable and Cost-Effective

📧 Email Notifications using SES

💾 NoSQL data persistence with DynamoDB

🔐 IAM-secured integration

💡 Future Enhancements

Add Order Status Tracking

Integrate AWS SNS for push notifications

Deploy via Terraform or AWS CDK

Add a frontend order history dashboard

👨‍💻 Author

Siva Bhargav Bachala
AWS Certified Solutions Architect – Associate
Email: sivabhargav7256@gmail.com
