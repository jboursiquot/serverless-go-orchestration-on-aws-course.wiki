Now that we know how the Serverless Application Model works, we’ll examine the SAM template for our `Shoutout`application. Head over to [github.com/jboursiquot/serverless-go-orchestration-on-aws] click the `template.yaml`:

AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: >
  Shoutout Slack Slash Command

Parameters:
  slackToken:
    Type : AWS::SSM::Parameter::Value<String>
    Default: '/shoutouts/SLACK_TOKEN'

Globals:
  Api:
    Name: shoutouts-agw

Resources:
  ShoutoutTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: Shoutouts
      AttributeDefinitions:
        - 
          AttributeName: ID
          AttributeType: S
        -
          AttributeName: Timestamp
          AttributeType: S
        -
          AttributeName: TeamID
          AttributeType: S
      KeySchema:
        - 
          AttributeName: ID
          KeyType: HASH
      ProvisionedThroughput: 
        ReadCapacityUnits: 5
        WriteCapacityUnits: 5
      GlobalSecondaryIndexes:
        - 
          IndexName: shoutoutIndex
          KeySchema: 
            - 
              AttributeName: TeamID
              KeyType: HASH
            - 
              AttributeName: Timestamp
              KeyType: RANGE
          Projection: 
            ProjectionType: ALL
          ProvisionedThroughput: 
            ReadCapacityUnits: 5
            WriteCapacityUnits: 5

  ShoutoutQueue:
    Type: AWS::SQS::Queue

  ShoutoutQueueUrlParameter:
    Type: "AWS::SSM::Parameter"
    DependsOn: ShoutoutQueue
    Properties:
      Name: "/shoutouts/QUEUE_URL"
      Type: "String"
      Value: !Ref ShoutoutQueue
      Description: "Shoutout Queue URL"

  ShoutoutRole:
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
      - PolicyName: shoutout-policy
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
              Resource: !GetAtt ShoutoutQueue.Arn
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
                - !GetAtt ShoutoutTable.Arn
                - !Join [ "/", [!GetAtt ShoutoutTable.Arn, "index", "*" ]]

  ShoutoutHandlerFunction:
    Type: AWS::Serverless::Function
    DependsOn: [ShoutoutQueueUrlParameter, ShoutoutRole]
    Properties:
      Role: !GetAtt ShoutoutRole.Arn
      CodeUri: build/shoutouthandler.zip
      Handler: shoutouthandler
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128
      Events:
        SlashCommand:
          Type: Api
          Properties:
            Path: /shoutout
            Method: GET
      Environment:
        Variables:
          SLACK_TOKEN: !Ref slackToken
          QUEUE_URL: !GetAtt ShoutoutQueueUrlParameter.Value

  ShoutoutProcessorFunction:
    Type: AWS::Serverless::Function
    DependsOn: ShoutoutRole
    Properties:
      Role: !GetAtt ShoutoutRole.Arn
      CodeUri: build/shoutoutprocessor.zip
      Handler: shoutoutprocessor
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128
      Events:
        SQSEvent:
          Type: SQS
          Properties:
            Queue: !GetAtt ShoutoutQueue.Arn
            BatchSize: 10
      Environment:
        Variables:
          STATE_MACHINE_ARN: !Ref StateMachine

  ShoutoutSaverFunction:
    Type: AWS::Serverless::Function
    DependsOn: ShoutoutRole
    Properties:
      Role: !GetAtt ShoutoutRole.Arn
      CodeUri: build/shoutoutsaver.zip
      Handler: shoutoutsaver
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128

  ShoutoutMetricsFunction:
    Type: AWS::Serverless::Function
    DependsOn: ShoutoutRole
    Properties:
      Role: !GetAtt ShoutoutRole.Arn
      CodeUri: build/shoutoutmetrics.zip
      Handler: shoutoutmetrics
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128

  ShoutoutCallbackFunction:
    Type: AWS::Serverless::Function
    DependsOn: ShoutoutRole
    Properties:
      Role: !GetAtt ShoutoutRole.Arn
      CodeUri: build/shoutoutcallback.zip
      Handler: shoutoutcallback
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128

  StateMachine:
    Type: AWS::StepFunctions::StateMachine
    Properties:
      StateMachineName: shoutout-processor
      DefinitionString: !Sub
        |-
        {
          "Comment": "Processes an incoming payload from the Shoutout Slack Slash command.",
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
              "Resource": "arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:${ShoutoutCallbackFunction}",
              "End": true
            }
          }
        }
      RoleArn: !GetAtt StateMachineRole.Arn

  StateMachineRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Statement:
        - Effect: Allow
          Principal:
            Service: [states.us-east-1.amazonaws.com]
          Action: ['sts:AssumeRole']
      Policies:
      - PolicyName: shoutout-statemachine-policy
        PolicyDocument:
          Statement:
          - Effect: Allow
            Action: ['lambda:InvokeFunction']
            Resource: '*' 

Outputs:
  ShoutoutAPI:
    Description: "API Gateway endpoint URL for Shoutout service"
    Value: !Sub "https://${ServerlessRestApi}.execute-api.${AWS::Region}.amazonaws.com/Prod/shoutout/"


Scroll down until you find or simply search for the `ShoutoutHandlerFunction`definition which should look like this:

  ShoutoutHandlerFunction:
    Type: AWS::Serverless::Function
    DependsOn: [ShoutoutQueueUrlParameter, ShoutoutRole]
    Properties:
      Role: !GetAtt ShoutoutRole.Arn
      CodeUri: build/shoutouthandler.zip
      Handler: shoutouthandler
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128
      Events:
        SlashCommand:
          Type: Api
          Properties:
            Path: /shoutout
            Method: GET
      Environment:
        Variables:
          SLACK_TOKEN: !Ref slackToken
          QUEUE_URL: !GetAtt ShoutoutQueueUrlParameter.Value

Let’s examine this function more closely. First the name `ShoutoutHandlerFunction` is an arbitrary one. You can name your resources whatever you like but do make them something meaningful within the context of your template or application.

Next, the `Type: AWS::Serverless::Function`is what tells CloudFormation that this resource is a Lambda function. The `DependsOn`is there to specifically tell CloudFormation that we want to wait until the `ShoutoutQueueUrlParameter`and `ShoutoutRole`resources have been created before this function. You don’t always need to use this technique but it comes in handy when CF cannot quite determine the dependency between resources.

The properties of this function include an explicit `Role` that we’ve defined earlier in the template. Feel free to explore that role later on but for now, know that we need to attach additional policies to the role our functions will use and for that reason, chose not to let SAM implicitly create the roles for us—which is what it would have done if we didn’t do so explicitly here.

The `CodeUri`points to the artifact that we’ll build and zip up for upload.

The `Handler`in this case will be the name of the executable that we package up in the zip file, in this case, `shoutouthandler`. The `Runtime`bit indicates that we want a Go runtime.

`Tracing`set to “Active” here means that with this single flag, we’ve enabled distributed tracing with AWS X-Ray in our app for this function. We’ll see what that translates into on the AWS Console later on but it’s very powerful stuff. 

We’re okay with the minimum amount of memory allocation of 128 MB. 

The `Events`portion is where things get a little more interesting. 

	Events:
        SlashCommand:
          Type: Api
          Properties:
            Path: /shoutout
            Method: GET

Here we define a resource of type `Api`which is a shorthand that ends up creating a fully operational AWS API Gateway. We define a route that will respond to a `GET`request to the `/shoutout`path. We’ll need to obtain the API Gateway URL and append this endpoint to it to get the fully-qualified endpoint we’ll need when we configure our Slack integration.

Let’s take a quick look at the `ShoutoutProcessorFunction `. Most of it should look familiar so let’s focus on the `Events`section. Here you’ll notice that we’re declaring that the event source is an SQS queue whose location we obtain from an SQS queue resource we’ve also declared earlier on in this template. Note the `BatchSize`property of 10. This means that every time this function is invoked by AWS Lambda due to messages showing up in the queue, we’ll have anywhere from 1 to 10 of those messages to process, so keep that in mind.

  ShoutoutProcessorFunction:
    Type: AWS::Serverless::Function
    DependsOn: ShoutoutRole
    Properties:
      Role: !GetAtt ShoutoutRole.Arn
      CodeUri: build/shoutoutprocessor.zip
      Handler: shoutoutprocessor
      Runtime: go1.x
      Tracing: Active
      MemorySize: 128
      Events:
        SQSEvent:
          Type: SQS
          Properties:
            Queue: !GetAtt ShoutoutQueue.Arn
            BatchSize: 10
      Environment:
        Variables:
          STATE_MACHINE_ARN: !Ref StateMachine

Lastly, the `Environment`property is where you set environment variables that you need to pass into your function at invocation time. We’ll come back to the `StateMachine` in a bit but for now, let’s see about deploying this stack, shall we?

— — —

We’ll use the Docker container you downloaded as part of the pre-requisite for this course for the deploy. When we launch the container, we’ll provide a few parameters to be used for our deployment to work properly. Those parameters include:

- A directory mapping for the source code we checked out earlier
- `AWS_SECRET_ACCESS_KEY `, `AWS_ACCESS_KEY_ID `and optionally, an `AWS_REGION`as environment variables. The key and secret should be set to those of a user on your AWS account. 

> See Appendix 2 for instructions on setting up a user account with the appropriate access privileges to your AWS account. 

We’ll launch into our container with the following command:

`$ docker run -it jboursiquot/shoutout -e ...` // TODO get the right incantation here

Once inside the container, we’ll verify that application can build and that our SAM template is valid.

$ make build

The root of our directory contains a Makefile with a `build`target in it which comprises all the `go build` statements we need to compile every single one of our lambdas. If you haven’t used Make before, I highly recommend you learn it. It’s still a valuable tool to know 42 years after its first appearance.

$ sam validate
2018-12-20 05:44:07 Found credentials in shared credentials file: ~/.aws/credentials
/Users/jboursiquot/dev/go/src/github.com/jboursiquot/shoutouts/template.yaml is a valid SAM Template

The `sam validate`command will do what it implies but also ensure that there are AWS credentials available in the environment for subsequent commands to work properly.

Next, we’ll test all of our Lambda functions using the following:

$ make test

If you take a peek at the Makefile, you’ll see that the `test` target does a couple of things, first it issues a `go test ./...`which runs all the tests for our Go code, and second, it invokes each one of our Lambda functions with a JSON file path which basically allows us to emulate the events that will trigger our functions when they’re out on AWS. We’ll dive a little deeper into how to build and test our functions in the next section but for now, let’s make progress towards deploying this app.

———

Before we can deploy our app, we need to configure our Slack application because we’ll need some information from Slack to properly configure our own application.

Navigate to the slack.com and select a workspace you manage. You can get to the Integrations section of your Slack workspace directly with `https://<workspace>.slack.com/apps/manage/custom-integrations`. Select “Slash Commands” and click the “Add Configuration”. Now enter “/shoutout” in the “Choose Command” prompt. Take a look at the options available but focus on the URL input in the “Integration Settings” section. We’ll need to provide an endpoint for Slack to send request to when a user submits a shoutout. Let’s go get it.

Back in our AWS Lambda console where you should still have the “shoutout” application still showing its resources, click the API Gateway resource. Once that opens up, navigate to “Stages” > “Prod” and copy the Invoke URL of the `/command`path. That’s the endpoint you’ll need to provide the Slack integration. 

Back in the Slack console, paste in the endpoint you’ve just copied from the AWS Console. You can tweak the rest of your integration to your heart’s content (e.g. add an icon, customize the username that the command posts as, etc). Save your changes. Before leaving this page, copy the “Token” value. We’ll need it to verify that incoming requests are from this workspace.

Head back to our AWS console and this time, navigate to Systems Manager > Parameter Store. This is where we store parameters that we want to feed into our stack at deploy time and as environment variables at run time. There’s more information about Parameter Store in Appendix 3.

Click “Create Parameter” and specify a name of `/shoutouts/slack-token`
and paste the token you copied from the Slack console into the “Value” field. Save your parameter.

What you’ve just done is make it possible for CloudFormation to pull this parameter during stack deployment time. How so? Open up the `template.yaml` file again and note the following near the top of the template:

Parameters:
  slackToken:
    Type : AWS::SSM::Parameter::Value<String>
    Default: '/shoutouts/slack-token'

Further down into the template, the `slackToken`paremeter can be referenced. For example, when setting the `SLACK_TOKEN` environment variable in our `ShoutoutHandlerFunction`definition:

      Environment:
        Variables:
          SLACK_TOKEN: !Ref slackToken

Okay, now we’re ready to take a stab at our deployment.

— — —

Switch back to your shell and into the running Docker container we launched earlier and enter the following command:

$ make deploy
...

The `deploy` target triggers a number of steps, including testing, building, packaging, and publishing our application. If all goes well, you should see output similar to below.

$ ...

Now let’s go into our AWS console and see what got created. Navigate to the Lambda area, selection “Applications” and select the name of the “shoutout” application. You can see the list of resources that got created as part of the CloudFormation stack, including our API Gateway, SQS queue, and Lambda functions.

So does it work? Let’s find out.

Let’s head over to our Slack workspace where we should be able to type `/shoutout` and see that Slack recognizes the command since we’ve already configured the integration a few moments ago. If you hit `Enter` and if all goes well, you will notice a slight delay while the functions go through a cold start but should eventually see output like the following:

This command allows you to give shoutouts to your teammates for living or exemplifying the core values of the organization.
Get help
`/shoutout help`
Show ANet's Core Values
`/shoutout help values`
Give a shoutout
`/shoutout @username <core-value-abbrev> <comment>`
List shoutouts (defaults to last 5)
`/shoutout @username list`
List shoutouts (limit to last 10)
`/shoutout @username list limit=10`
Graph shoutouts (defaults to current year)
`/shoutout @username graph`
Graph shoutouts (all of 2018)
`/shoutout @username graph year=2018`

And there you have it! You’ve configured and deployed your own production-grade serverless application stack.

Now let’s see what’s involved in writing our Go-based Lambda functions.