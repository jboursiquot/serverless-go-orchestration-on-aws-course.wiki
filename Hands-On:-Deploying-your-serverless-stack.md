Now that we know how the Serverless Application Model works, we’ll examine the SAM template for our `Shoutout` application. Head over to [https://github.com/jboursiquot/shoutouts](https://github.com/jboursiquot/shoutouts) click the `deploy/sam.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: Shoutouts Slack Slash Command

Globals:
  Api:
    Name: shoutouts-agw

Resources:
  ShoutoutsTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: Shoutouts
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - 
          AttributeName: ID
          AttributeType: S
        -
          AttributeName: RecipientID
          AttributeType: S
      KeySchema:
        - 
          AttributeName: ID
          KeyType: HASH
      GlobalSecondaryIndexes:
        - 
          IndexName: RecipientIDIndex
          KeySchema: 
            - 
              AttributeName: RecipientID
              KeyType: HASH
          Projection: 
            ProjectionType: ALL

  ShoutoutsQueue:
    Type: AWS::SQS::Queue

  ShoutoutsQueueUrlParameter:
    Type: "AWS::SSM::Parameter"
    DependsOn: ShoutoutsQueue
    Properties:
      Name: "/shoutouts/queue-url"
      Type: "String"
      Value: !Ref ShoutoutsQueue
      Description: "Shoutouts Queue URL"

  ShoutoutsRole:
    Type: AWS::IAM::Role
    Description: Lambda execution role for all lambda functions.
    Properties:
      AssumeRolePolicyDocument:
        Statement:
        - Effect: Allow
          Principal:
            Service: [lambda.amazonaws.com]
          Action: ['sts:AssumeRole']
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AWSLambdaExecute
        - arn:aws:iam::aws:policy/AWSXrayWriteOnlyAccess
        - arn:aws:iam::aws:policy/AmazonSSMReadOnlyAccess
        - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
        - arn:aws:iam::aws:policy/service-role/AWSLambdaRole
        - arn:aws:iam::aws:policy/service-role/AWSLambdaSQSQueueExecutionRole
      Policies:
      - PolicyName: shoutouts-policy
        PolicyDocument:
          Statement:
            - Effect: "Allow"
              Action: 
                - "states:StartExecution"
                - "cloudwatch:PutMetricData"
              Resource: "*"
            - Effect: "Allow"
              Action:
                - "sqs:DeleteMessage"
                - "sqs:DeleteMessageBatch"
                - "sqs:SendMessageBatch"
                - "sqs:SendMessage"
              Resource: !GetAtt ShoutoutsQueue.Arn
            - Effect: "Allow"
              Action:
                - "dynamodb:Query"
                - "dynamodb:Scan"
                - "dynamodb:BatchGetItem"
                - "dynamodb:BatchWriteItem"
                - "dynamodb:GetItem"
                - "dynamodb:PutItem"
                - "dynamodb:UpdateItem"
              Resource:
                - !GetAtt ShoutoutsTable.Arn
                - !Join [ "/", [!GetAtt ShoutoutsTable.Arn, "index", "*" ]]

  ShoutoutHandlerFunction:
    Type: AWS::Serverless::Function
    DependsOn: [ShoutoutsQueueUrlParameter, ShoutoutsRole]
    Properties:
      Role: !GetAtt ShoutoutsRole.Arn
      CodeUri: ../build/handler.zip
      Handler: handler
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128
      Events:
        SlashCommand:
          Type: Api
          Properties:
            Path: /shoutout
            Method: POST
      Environment:
        Variables:
          SLACK_TOKEN: '{{resolve:secretsmanager:SlackToken}}'
          QUEUE_URL: !GetAtt ShoutoutsQueueUrlParameter.Value
          TABLE_NAME: !Ref ShoutoutsTable

  ShoutoutProcessorFunction:
    Type: AWS::Serverless::Function
    DependsOn: ShoutoutsRole
    Properties:
      Role: !GetAtt ShoutoutsRole.Arn
      CodeUri: ../build/processor.zip
      Handler: processor
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128
      Events:
        SQSEvent:
          Type: SQS
          Properties:
            Queue: !GetAtt ShoutoutsQueue.Arn
            BatchSize: 10
      Environment:
        Variables:
          STATE_MACHINE_ARN: !Ref ShoutoutsStateMachine

  ShoutoutSaverFunction:
    Type: AWS::Serverless::Function
    DependsOn: ShoutoutsRole
    Properties:
      Role: !GetAtt ShoutoutsRole.Arn
      CodeUri: ../build/saver.zip
      Handler: saver
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128
      Environment:
        Variables:
          TABLE_NAME: !Ref ShoutoutsTable

  ShoutoutMetricsFunction:
    Type: AWS::Serverless::Function
    DependsOn: ShoutoutsRole
    Properties:
      Role: !GetAtt ShoutoutsRole.Arn
      CodeUri: ../build/metrics.zip
      Handler: metrics
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128
      Environment:
        Variables:
          METRIC_NAMESPACE: '{{resolve:ssm:"/shoutouts/metric-namespace":1}'

  ShoutoutCallback:
    Type: AWS::Serverless::Function
    DependsOn: ShoutoutsRole
    Properties:
      Role: !GetAtt ShoutoutsRole.Arn
      CodeUri: ../build/callback.zip
      Handler: callback
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128

  ShoutoutsStateMachine:
    Type: AWS::StepFunctions::StateMachine
    Properties:
      StateMachineName: shoutouts-processor
      DefinitionString: !Sub
        |-
        {
          "Comment": "Processes an incoming payload from the Shoutouts Slack Slash command.",
          "StartAt": "save",
          "Version": "1.0",
          "TimeoutSeconds": 90,
          "States":
          {
            "save": {
              "Type": "Task",
              "Resource": "arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:${ShoutoutSaverFunction}",
              "TimeoutSeconds": 30,
              "Next": "metrics"
            },
            "metrics": {
              "Type": "Task",
              "TimeoutSeconds": 30,
              "Resource": "arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:${ShoutoutMetricsFunction}",
              "Next": "callback"
            },
            "callback": {
              "Type": "Task",
              "TimeoutSeconds": 30,
              "Resource": "arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:${ShoutoutCallback}",
              "End": true
            }
          }
        }
      RoleArn: !GetAtt ShoutoutsStateMachineRole.Arn

  ShoutoutsStateMachineRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Statement:
        - Effect: Allow
          Principal:
            Service: [states.us-east-1.amazonaws.com]
          Action: ['sts:AssumeRole']
      Policies:
      - PolicyName: shoutouts-statemachine-policy
        PolicyDocument:
          Statement:
          - Effect: Allow
            Action: ['lambda:InvokeFunction']
            Resource: '*' 

Outputs:
  ShoutoutsAPIEndpoint:
    Description: "API Gateway endpoint URL for Shoutouts service"
    Value: !Sub "https://${ServerlessRestApi}.execute-api.${AWS::Region}.amazonaws.com/Prod/shoutout/"

```

First item to take notice of is the transform statement near the top of the document: `Transform: AWS::Serverless-2016-10-3`. This tells the CloudFormation service that there will be some shorthands in this template that it needs to "unpack" so to speak. In that sense, SAM is really nothing more than a less verbose way of defining AWS resources inside of a plain old CloudFormation stack.

Scroll down until you find or simply search for the `ShoutoutHandlerFunction` definition which should look like this:

```yaml
  ShoutoutHandlerFunction:
    Type: AWS::Serverless::Function
    DependsOn: [ShoutoutsQueueUrlParameter, ShoutoutsRole]
    Properties:
      Role: !GetAtt ShoutoutsRole.Arn
      CodeUri: ../build/handler.zip
      Handler: handler
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128
      Events:
        SlashCommand:
          Type: Api
          Properties:
            Path: /shoutout
            Method: POST
      Environment:
        Variables:
          SLACK_TOKEN: '{{resolve:secretsmanager:SlackToken}}'
          QUEUE_URL: !GetAtt ShoutoutsQueueUrlParameter.Value
          TABLE_NAME: !Ref ShoutoutsTable
```

Let’s examine this function more closely. First, the name `ShoutoutHandlerFunction` is an arbitrary one. It represents the "logical ID" CloudFormation gives to your resources inside the template. You can name your resources whatever you like but do make them something meaningful within the context of your template or application.

Next, the `Type: AWS::Serverless::Function` is what tells CloudFormation that this resource is a Lambda function. The `DependsOn` is there to specifically tell CloudFormation that we want to wait until the `ShoutoutQueueUrlParameter` and `ShoutoutRole` resources have been created before this function. You don’t always need to use this technique but it comes in handy when CF cannot quite determine the dependency between resources.

The properties of this function include an explicit `Role` that we’ve defined earlier in the template. Feel free to explore that role later on but for now, know that we need to attach additional policies to the role our functions will use and for that reason, chose not to let SAM implicitly create the roles for us—which is what it would have done if we didn’t do so explicitly here.

The `CodeUri` points to the artifact that we’ll build and zip up for upload.

The `Handler` in this case will be the name of the executable that we package up in the zip file, in this case, `handler`. The `Runtime` bit indicates that we want a Go runtime.

`Tracing` set to “Active” here means that with this single flag, we’ve enabled distributed tracing with AWS X-Ray in our app for this function. We’ll see what that translates into on the AWS Console later on but it’s very powerful stuff. 

We’re okay with the minimum amount of memory allocation of 128 MB. To learn more about resource allocation and pricing in lamnda, see the [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/) page.

The `Events` portion is where things get a little more interesting. 

```yaml
  Events:
    SlashCommand:
      Type: Api
      Properties:
        Path: /shoutout
        Method: POST
```

Here we define a resource of type `Api` which is a shorthand that ends up creating a fully operational [AWS API Gateway](https://aws.amazon.com/api-gateway/). We define a route that will respond to a `POST` request to the `/shoutout` path. We’ll need to obtain the API Gateway URL and append this endpoint to it to get the fully-qualified endpoint we’ll need when we configure our Slack integration.

Let’s take a quick look at the `ShoutoutProcessorFunction `. Most of it should look familiar so let’s focus on the `Events` section. Here you’ll notice that we’re declaring that the event source is an SQS queue whose location we obtain from an SQS queue resource we’ve also declared earlier on in this template. Note the `BatchSize` property of 10. This means that every time this function is invoked by AWS Lambda due to messages showing up in the queue, we’ll have anywhere from 1 to 10 of those messages to process, so keep that in mind.

```yaml
  ShoutoutProcessorFunction:
    Type: AWS::Serverless::Function
    DependsOn: ShoutoutsRole
    Properties:
      Role: !GetAtt ShoutoutsRole.Arn
      CodeUri: ../build/processor.zip
      Handler: processor
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128
      Events:
        SQSEvent:
          Type: SQS
          Properties:
            Queue: !GetAtt ShoutoutsQueue.Arn
            BatchSize: 10
      Environment:
        Variables:
          STATE_MACHINE_ARN: !Ref ShoutoutsStateMachine
```

Lastly, the `Environment` property is where you set environment variables that you need to pass into your function at deploy time. We’ll come back to the `StateMachine` in a bit but for now, let’s see about deploying this stack, shall we?

## Building & Testing

If you want to follow along, you'll need to have an AWS account and configure the [AWS CLI](https://aws.amazon.com/cli/) locally with credentials that are allowed to create all the resources we talked about earlier.

> The walkthrough assumes a Linux/Unix/MacOS environment but a Windows Subsystem for Linux (WSL) environment is also suitable.

If you haven't already, clone the Shoutouts project locally from [https://github.com/jboursiquot/shoutouts](https://github.com/jboursiquot/shoutouts).

You will need to have the following variables in your own local enviroment: `GO111MODULE`, `BUCKET`, `SLACK_TOKEN`, `METRIC_NAMESPACE`. You can use the shell commands below to set them up with the appropriate values for you:

```
export GO111MODULE=on
export BUCKET=jboursiquot-shoutouts
export SLACK_TOKEN="1234567890"
export METRIC_NAMESPACE="Shoutouts"
```

> If you are working inside the `$GOPATH`, `GO111MODULE=on` is how we tell the go tool chain to use its modules feature. We'll talk more about the other variables later on.

The root of our directory contains a `Makefile` with a `build` target in it which comprises all the `go build` statements we need to compile every single one of our lambdas. If you haven’t used `Make` before, I highly recommend you learn it. It’s still a valuable tool to know 42 years after its first appearance.

Let's ensure we're able to successfully compile all the Go code in the project:

```
$ make build
```

Next, we'll validate the SAM template, a process which ensures we don't have malformed items or errors in our CloudFormation resource definitions.

```
$ sam validate --template deploy/sam.yaml
2019-03-08 12:08:08 Found credentials in shared credentials file: ~/.aws/credentials
/Users/jboursiquot/dev/go/src/github.com/jboursiquot/shoutouts/deploy/sam.yaml is a valid SAM Template
```

The `sam validate` command will do what it implies but also ensure that there are AWS credentials available in the environment for subsequent commands to work properly.

Next, we’ll test all of our Lambda functions using the following:

```
$ make test
```

If you take a peek at the `Makefile`, you’ll see that the `test` target which runs out Go tests (`go test -race -v ./...`).

> :bulb: During local testing, you can also invoke Lambda functions with a JSON file path which basically allows you to emulate the events that will trigger your functions when they’re out on AWS. At the time of this writing however, the `sam` CLI is not well documented on how to generate the sample event JSON but that should change soon. Check the [documentation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-local-generate-event.html).

## Deploying

Before we can deploy our app, we need to configure our Slack application because we’ll need some information from Slack to properly configure our own application.

### Configure Slack App

1. Navigate to the slack.com and select a workspace you manage. You can get to the Integrations section of your Slack workspace directly with `https://<workspace>.slack.com/apps/manage/custom-integrations`.
2. Select “Slash Commands” and click the “Add Configuration”.
3. Enter “/shoutout” in the “Choose Command” prompt.
4. Take a look at the options available but focus on the URL input in the “Integration Settings” section. We’ll need to provide an endpoint for Slack to send request to when a user submits a shoutout. Let’s go get it.
5. Back in our AWS Lambda console where you should still have the “shoutout” application still showing its resources, click the API Gateway resource.
6. Once our API Gateway resource opens up, navigate to “Stages” > “Prod” and copy the Invoke URL of the `/command` path. That’s the endpoint you’ll need to provide the Slack integration. 
7. Back in the Slack console, paste in the endpoint you’ve just copied from the AWS Console. You can tweak the rest of your integration to your heart’s content (e.g. add an icon, customize the username that the command posts as, etc). Save your changes.
8. Before leaving this Slack app configuration page, copy the “Token” value. We’ll need it to verify that incoming requests are from this workspace.

### Storing & Using Secrets

We never want to commit sensitive information directly in our code. We also want to easily refer to it when we're deploying our application. AWS offers a couple of services for configuration storage and retrieval that work well with CloudFormation: Systems Manager Parameter Store (SSM) and Secrets Manager.

We have some configuration data we'd like to store (more on that later) but our Slack token is a rather special kind of configuration in that it's rather sensitive. We'll opt to store non-sensitive configuration data in SSM Parameter Store while using Secrets Manager for the more sensitive items.

We could manually store our newly-generated Slack token in the AWS Secrets Manager console but we'll leverage Infrastructure as Code techniques here again to do that work and ensure it's reproducible and self-documenting.

Let's take a look at `deploy/params.yaml`.

```
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: Shoutouts configuration parameters

Parameters:
  slackToken:
    Type: String
    Description: "Slack app token"
    Default: OverrideMe
  metricNamespace:
    Type: String
    Description: "CloudWatch Metrics Namespace"
    Default: OverrideMe

Resources:

  MetricNamespace:
    Type: "AWS::SSM::Parameter"
    Properties:
      Name: "/shoutouts/metric-namespace"
      Type: "String"
      Value: !Ref metricNamespace
      Description: "CloudWatch Metrics Namespace"

  SlackToken:
    Type: 'AWS::SecretsManager::Secret'
    Properties:
      Name: SlackToken
      Description: "Slack app token"
      SecretString: !Ref slackToken
```

The gist here is that we're creating an `SSM::Parameter` resource where we're storing the namespace of the metrics we'll be collecting in our app (more on that later) and we're also creating a `SecretsManager::Secret` to house our Slack token. When we deploy this stack with CloudFormation we'll provide the values for the `metricNamespace` and the `slackToken` template parameters.

Deploy the stack with the following command:

```
$ make params
```

What you’ve just done is make it possible for CloudFormation to pull these parameters during stack deployment time. How so? Open up `deploy/sam.yaml` again and take a look at `ShoutoutHandlerFunction` once more:

```
  ShoutoutHandlerFunction:
    Type: AWS::Serverless::Function
    DependsOn: [ShoutoutsQueueUrlParameter, ShoutoutsRole]
    Properties:
      Role: !GetAtt ShoutoutsRole.Arn
      CodeUri: ../build/handler.zip
      Handler: handler
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128
      Events:
        SlashCommand:
          Type: Api
          Properties:
            Path: /shoutout
            Method: POST
      Environment:
        Variables:
          SLACK_TOKEN: '{{resolve:secretsmanager:SlackToken}}'
          QUEUE_URL: !GetAtt ShoutoutsQueueUrlParameter.Value
          TABLE_NAME: !Ref ShoutoutsTable
```

In the `Environment` section notice how we instruct CloudFormation to "resolve" the `SlackToken` we stored back in `deploy/params.yaml`. This way, we don't have to worry about how this secret gets rotated for our application. 

> There's a lot more to learn about SSM Parameter Store and Secrets Manager when it comes to CloudFormation. Orient yourself by checking out this [link](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/dynamic-references.html).

Okay, now we’re ready to take a stab at our deployment.

### Deploying with SAM

Switch back to your shell and issue the following command:

```
$ make deploy
...
```

The `deploy` target triggers a number of steps, including testing, building, packaging, and publishing our application. 

Now let’s go into our AWS console and see what got created. Navigate to the Lambda area, selection “Applications” and select the name of the “shoutout” application. You can see the list of resources that got created as part of the CloudFormation stack, including our API Gateway, SQS queue, and Lambda functions.

So does it work? Let’s find out.

Let’s head over to our Slack workspace where we should be able to type `/shoutout` and see that Slack recognizes the command since we’ve already configured the integration a few moments ago. If you hit `Enter` and if all goes well, you will notice a slight delay while the functions go through a cold start but should eventually see output like the following:

```
Shoutouts APP [10:27 AM]
This command allows you to give shoutouts to your teammates for exemplifying the core values of the organization.

Get help
`/shoutout help`
Show Core Values
`/shoutout help values`
Give a shoutout
`/shoutout @username <core-value-abbrev> <comment>`
List shoutouts for a user
/shoutout list @username
```

And there you have it! You’ve configured and deployed your own production-grade serverless application stack.

Now let’s see what’s involved in writing our Go-based Lambda functions.