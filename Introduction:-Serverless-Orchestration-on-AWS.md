## About “Serverless”
In this course, we’ll refer to the term “serverless” to mean any compute infrastructure or platform service that we do not have to manage ourselves. This means using Functions as a Service (FaaS) instead of managing “instances” or containers and using managed databases with HTTP-based API endpoints or SDKs instead of running our own database cluster, for example.

This course will leverage AWS Lambda for the compute layer where we’ll have our business logic. AWS API Gateway will expose the entry point into the application. Our data will be stored in DynamoDB.

## About “Orchestration”
We’ll also define “orchestration” to mean the coordination of these compute and platform services to achieve the desired outcome. Think of “orchestration” as how you stitch together the various components of your serverless application to create workflows where the output of each step feeds into the next as input until the goal is achieved.

This course will make use of AWS Step Functions to manage the workflow(s) that make up our application. We will also leverage AWS SQS to reliably queue up asynchronous operations.

## Build & Deployment
Managing the building and deployment of our multiple components should not be done by hand on the AWS console. We want a predictable and reliable way of defining all of the pieces and resources needed by our application on the AWS platform. For that, we’ll need to use Infrastructure as Code (IaC) tooling.

This course will use the Serverless Application Model or SAM for short and the SAM CLI tool to create and manage the CloudFormation template that will describe the resources our application needs within AWS.

## Logging, Tracing & Metrics
It can be difficult to troubleshoot serverless applications due in part to the fact that we have several interacting components. Knowing which part of the application failed and at what point during the request is critical to the observability of the system as a whole. Logging, tracing, and metrics are the mechanisms we’ll use for this work.

This course will rely on CloudWatch Logs for logging, X-Ray for traceability, and CloudWatch Metrics for metric collection.

## Ready, Set, Go!
To write our application logic, our programming language of choice will be Go (golang), which is well-suited for the serverless environment with its relatively small binaries and fast startup times. If you’ve never programmed in Go, have no fear. We’ll talk through the code step by step for clarity and you will see how approachable it is to newcomers.

This training will feel like a mix of operations and development by design. It will deepen your understanding of cloud-native infrastructure building while giving you some best practices and patterns you can use for your own projects. With that, let’s dive into the application we’ll be building.