Serverless applications are more than just functions. The typical serverless application reacts to events from other parts of the infrastructure and needs access to additional resources such as databases and APIs. It is ill-advised to manually handle this setup and configuration. Effectively managing these concerns requires tooling and that’s where the AWS [Serverless Application Model](https://aws.amazon.com/serverless/sam/) or SAM comes in.

> [Installing the SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html)

## Templates

AWS SAM is an open-source framework you can use to define your serverless application stack. It is comprised of a template specification and a command line tool. The template specification is a shorthand for and an extension of [CloudFormation](https://aws.amazon.com/cloudformation/), AWS’ infrastructure provisioning and management tool. An example SAM template looks like the following:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: 'AWS::Serverless-2016-10-31'
Resources:
  MyFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: build/myfunction.zip
      Handler: hello
      Runtime: go1.x
```

The above template defines a `MyFunction` resource as a function whose executable code is stored in a local `build` folder and whose handler `hello` will be called when an event triggers the function’s execution.

The SAM CLI tool makes handling the generation and validation of your SAM templates easier. It also provides a local Lambda-like environment you can use to test your functions before deploying them to the cloud. It wraps a few of the AWS CLI commands that use CloudFormation to package and deploy your applications as well. Invoking the SAM CLI tool looks like this:

> This training is based on SAM CLI version 1.36.0. Exact invocation or output may differ depending on your installed version.

## Initialize a SAM project

We can initialize a SAM project by running the `sam init` command.

```
sam init --name samapp --runtime go1.x --package-type Zip --app-template hello-world --tracing
```
```
Based on your selections, the only Template available is Hello World Example.
We will proceed to selecting the Template as Hello World Example.

Based on your selections, the only dependency manager available is mod.
We will proceed copying the template using mod.

Cloning from https://github.com/aws/aws-sam-cli-app-templates (process may take a moment)

    -----------------------
    Generating application:
    -----------------------
    Name: samapp
    Runtime: go1.x
    Architectures: x86_64
    Dependency Manager: mod
    Application Template: hello-world
    Output Directory: .

    Next steps can be found in the README file at ./samapp/README.md


    Commands you can use next
    =========================
    [*] Create pipeline: cd samapp && sam pipeline init --bootstrap
    [*] Validate SAM template: sam validate
    [*] Test Function in the Cloud: sam sync --stack-name {stack-name} --watch
```

```
tree samapp
```
```
samapp
├── Makefile
├── README.md
├── events
│   └── event.json
├── hello-world
│   ├── go.mod
│   ├── go.sum
│   ├── main.go
│   └── main_test.go
└── template.yaml

2 directories, 8 files
```

> :information_source: You may not have the `tree` command. If you're on a Mac and use Homebrew, install it with `brew install tree`.

> :information_source: Complete [SAM CLI Reference](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-command-reference.html).

```
cat template.yaml
```
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: >
  samapp
  
  Sample SAM Template for samapp

# More info about Globals: https://github.com/awslabs/serverless-application-model/blob/master/docs/globals.rst
Globals:
  Function:
    Timeout: 5
    Tracing: Active
  Api:
    TracingEnabled: True

Resources:
  HelloWorldFunction:
    Type: AWS::Serverless::Function # More info about Function Resource: https://github.com/awslabs/serverless-application-model/blob/master/versions/2016-10-31.md#awsserverlessfunction
    Properties:
      CodeUri: hello-world/
      Handler: hello-world
      Runtime: go1.x
      Architectures:
        - x86_64
      Events:
        CatchAll:
          Type: Api # More info about API Event Source: https://github.com/awslabs/serverless-application-model/blob/master/versions/2016-10-31.md#api
          Properties:
            Path: /hello
            Method: GET
      Environment: # More info about Env Vars: https://github.com/awslabs/serverless-application-model/blob/master/versions/2016-10-31.md#environment-object
        Variables:
          PARAM1: VALUE

Outputs:
  # ServerlessRestApi is an implicit API created out of Events key under Serverless::Function
  # Find out more about other implicit resources you can reference within SAM
  # https://github.com/awslabs/serverless-application-model/blob/master/docs/internals/generated_resources.rst#api
  HelloWorldAPI:
    Description: "API Gateway endpoint URL for Prod environment for First Function"
    Value: !Sub "https://${ServerlessRestApi}.execute-api.${AWS::Region}.amazonaws.com/Prod/hello/"
  HelloWorldFunction:
    Description: "First Lambda Function ARN"
    Value: !GetAtt HelloWorldFunction.Arn
  HelloWorldFunctionIamRole:
    Description: "Implicit IAM Role created for Hello World function"
    Value: !GetAtt HelloWorldFunctionRole.Arn
```

This default `template.yaml` file generated sets up some boilerplate to demonstrate how to declare functions and supporting resources. 

> :information_source: Curious about the different Architecture options for Lambda? Check out [Lambda instruction set architectures](https://docs.aws.amazon.com/lambda/latest/dg/foundation-arch.html) and in particular, the [Advantages of using arm64 architecture](https://docs.aws.amazon.com/lambda/latest/dg/foundation-arch.html#:~:text=Lambda%20functions%20that%20use%20arm64,video%20encoding%2C%20and%20simulation%20workloads).

## Testing Locally

The `aws-sam-cli` tool allows you to test your Lambda functions locally by leveraging Docker to execute your function code in a Lambda-like environment. Let's see how this works.

```
sam local --help
```
```
Usage: sam local [OPTIONS] COMMAND [ARGS]...

  Run your Serverless application locally for quick development & testing

Options:
  -h, --help  Show this message and exit.

Commands:
  generate-event  You can use this command to generate sample payloads from...
  invoke          Invokes a local Lambda function once.
  start-api       Sets up a local endpoint you can use to test your API.
                  Supports hot-reloading so you don't need to restart this
                  service when you make changes to your function.

  start-lambda    Starts a local endpoint you can use to invoke your local
                  Lambda functions.
```

Based on the help documentation provided for `sam local`, the `start-api` command is what we'll need in order to emulate the API Gateway proxy that triggers the `HelloWorldFunction` defined in the SAM template. Before we can start a local API to interact with we'll need to build the app. The `Makefile` produced by the `sam` CLI has a default target that does just that:

After issuing the command, you should see that `sam` starts a local environment you can send HTTP requests to at your localhost on port 3000.

Before we start the local API server, we'll need to build the application.

> :warning: Ensure you have Docker running before the next step.

```
make build
```
```
Building codeuri: /Users/jboursiquot/go/src/github.com/jboursiquot/samapp/hello-world runtime: go1.x metadata: {} architecture: x86_64 functions: HelloWorldFunction
Running GoModulesBuilder:Build

Build Succeeded

Built Artifacts  : .aws-sam/build
Built Template   : .aws-sam/build/template.yaml

Commands you can use next
=========================
[*] Validate SAM template: sam validate
[*] Invoke Function: sam local invoke
[*] Test Function in the Cloud: sam sync --stack-name {stack-name} --watch
[*] Deploy: sam deploy --guided
```

> :hourglass_flowing_sand: Note that the first time you do this, the `lambci/lambda:go1.x` Docker container image will have to be downloaded and can take some time.

Now that we have our application built, we can start the local API server.

```
sam local start-api
Mounting HelloWorldFunction at http://127.0.0.1:3000/hello [GET]
You can now browse to the above endpoints to invoke your functions. You do not need to restart/reload SAM CLI while working on your functions, changes will be reflected instantly/automatically. You only need to restart SAM CLI if you update your AWS SAM template
2021-12-05 18:12:27  * Running on http://127.0.0.1:3000/ (Press CTRL+C to quit)
```

Let's now test this endpoint by using `curl`.

```
curl localhost:3000/hello
```
```
Hello, 71.121.240.113
```

This demonstrates how you can test certain aspects of your Lambda-based development locally. That said, the tooling is still a work in progress, and not every service is supported for local development. This means that ultimately, you'll want to actually deploy and test against a dev or staging environment as part of the production readiness workflow.

> Stay up to date on aws-sam-cli's development here: https://github.com/awslabs/aws-sam-cli.

In this course, we have deliberately chosen to write and test our Go code by mocking external dependencies such as SQS and DynamoDB for two reasons:

1. Good idiomatic Go code leverages interfaces to work with dependencies
2. There are still too many hurdles associated with developing serverless software locally to make the experience as smooth as it should be despite recent advances. This has and will continue to get better.

## Deploying to AWS

Next, we'll deploy to AWS using the guided approach which will ask us a few questions about our stack so that the right arguments and configurations are supplied to the `sam` CLI.

```
sam deploy --guided
```

> The `--guided` flag will allow you to interactively configure the deployment process.

```
Configuring SAM deploy
======================

	Looking for config file [samconfig.toml] :  Not found

	Setting default arguments for 'sam deploy'
	=========================================
	Stack Name [sam-app]:
	AWS Region [us-east-1]:
	#Shows you resources changes to be deployed and require a 'Y' to initiate deploy
	Confirm changes before deploy [y/N]:
	#SAM needs permission to be able to create roles to connect to the resources in your template
	Allow SAM CLI IAM role creation [Y/n]:
	#Preserves the state of previously provisioned resources when an operation fails
	Disable rollback [y/N]:
	HelloWorldFunction may not have authorization defined, Is this okay? [y/N]: y
	Save arguments to configuration file [Y/n]:
	SAM configuration file [samconfig.toml]:
	SAM configuration environment [default]:

	Looking for resources needed for deployment:
	 Managed S3 bucket: aws-sam-cli-managed-default-samclisourcebucket-8qv4i8iwhkrr
	 A different default S3 bucket can be set in samconfig.toml

	Saved arguments to config file
	Running 'sam deploy' for future deployments will use the parameters saved above.
	The above parameters can be changed by modifying samconfig.toml
	Learn more about samconfig.toml syntax at
	https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-config.html

Uploading to sam-app/4b6f9a1007ba665b779f1583e7a7b0d4  4760083 / 4760083  (100.00%)

	Deploying with following values
	===============================
	Stack name                   : sam-app
	Region                       : us-east-1
	Confirm changeset            : False
	Disable rollback             : False
	Deployment s3 bucket         : aws-sam-cli-managed-default-samclisourcebucket-8qv4i8iwhkrr
	Capabilities                 : ["CAPABILITY_IAM"]
	Parameter overrides          : {}
	Signing Profiles             : {}

Initiating deployment
=====================
Uploading to sam-app/38e9569da2fc43ece71023f81f44827e.template  1272 / 1272  (100.00%)

Waiting for changeset to be created..
CloudFormation stack changeset
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Operation                                      LogicalResourceId                              ResourceType                                   Replacement
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+ Add                                          HelloWorldFunctionCatchAllPermissionProd       AWS::Lambda::Permission                        N/A
+ Add                                          HelloWorldFunctionRole                         AWS::IAM::Role                                 N/A
+ Add                                          HelloWorldFunction                             AWS::Lambda::Function                          N/A
+ Add                                          ServerlessRestApiDeployment47fc2d5f9d          AWS::ApiGateway::Deployment                    N/A
+ Add                                          ServerlessRestApiProdStage                     AWS::ApiGateway::Stage                         N/A
+ Add                                          ServerlessRestApi                              AWS::ApiGateway::RestApi                       N/A
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Changeset created successfully. arn:aws:cloudformation:us-east-1:191848360966:changeSet/samcli-deploy1665026712/f726cc45-b69a-4792-813d-f2fb8f70f374


2022-10-05 22:25:26 - Waiting for stack create/update to complete

CloudFormation events from stack operations (refresh every 0.5 seconds)
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
ResourceStatus                                 ResourceType                                   LogicalResourceId                              ResourceStatusReason
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
CREATE_IN_PROGRESS                             AWS::CloudFormation::Stack                     sam-app                                        User Initiated
CREATE_IN_PROGRESS                             AWS::IAM::Role                                 HelloWorldFunctionRole                         -
CREATE_IN_PROGRESS                             AWS::IAM::Role                                 HelloWorldFunctionRole                         Resource creation Initiated
CREATE_COMPLETE                                AWS::IAM::Role                                 HelloWorldFunctionRole                         -
CREATE_IN_PROGRESS                             AWS::Lambda::Function                          HelloWorldFunction                             -
CREATE_IN_PROGRESS                             AWS::Lambda::Function                          HelloWorldFunction                             Resource creation Initiated
CREATE_COMPLETE                                AWS::Lambda::Function                          HelloWorldFunction                             -
CREATE_IN_PROGRESS                             AWS::ApiGateway::RestApi                       ServerlessRestApi                              -
CREATE_IN_PROGRESS                             AWS::ApiGateway::RestApi                       ServerlessRestApi                              Resource creation Initiated
CREATE_COMPLETE                                AWS::ApiGateway::RestApi                       ServerlessRestApi                              -
CREATE_IN_PROGRESS                             AWS::Lambda::Permission                        HelloWorldFunctionCatchAllPermissionProd       -
CREATE_IN_PROGRESS                             AWS::ApiGateway::Deployment                    ServerlessRestApiDeployment47fc2d5f9d          -
CREATE_IN_PROGRESS                             AWS::Lambda::Permission                        HelloWorldFunctionCatchAllPermissionProd       Resource creation Initiated
CREATE_IN_PROGRESS                             AWS::ApiGateway::Deployment                    ServerlessRestApiDeployment47fc2d5f9d          Resource creation Initiated
CREATE_COMPLETE                                AWS::ApiGateway::Deployment                    ServerlessRestApiDeployment47fc2d5f9d          -
CREATE_IN_PROGRESS                             AWS::ApiGateway::Stage                         ServerlessRestApiProdStage                     -
CREATE_IN_PROGRESS                             AWS::ApiGateway::Stage                         ServerlessRestApiProdStage                     Resource creation Initiated
CREATE_COMPLETE                                AWS::ApiGateway::Stage                         ServerlessRestApiProdStage                     -
CREATE_COMPLETE                                AWS::Lambda::Permission                        HelloWorldFunctionCatchAllPermissionProd       -
CREATE_COMPLETE                                AWS::CloudFormation::Stack                     sam-app                                        -
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
CloudFormation outputs from deployed stack
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Outputs
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Key                 HelloWorldFunctionIamRole
Description         Implicit IAM Role created for Hello World function
Value               arn:aws:iam::191848360966:role/sam-app-HelloWorldFunctionRole-9TQQ4I91G6UI

Key                 HelloWorldAPI
Description         API Gateway endpoint URL for Prod environment for First Function
Value               https://cn2emsmc54.execute-api.us-east-1.amazonaws.com/Prod/hello/

Key                 HelloWorldFunction
Description         First Lambda Function ARN
Value               arn:aws:lambda:us-east-1:191848360966:function:sam-app-HelloWorldFunction-H4gJTQcxvQC8
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Successfully created/updated stack - sam-app in us-east-1
```

Once we have a successful deployment, we'll curl the API endpoint and hopefully see the a similar response to the one we got while testing locally.

```
curl https://cn2emsmc54.execute-api.us-east-1.amazonaws.com/Prod/hello/
```
```
Hello, 54.210.208.134
```

Time to get our hands dirty. Complete the exercise below before moving on to the next section on deployment.

## Inspecting our CloudFormation stack

The sam CLI does a good job of showing the CloudFormation stack events as the deploy happens and of subsequently showing us the Cloud resources that are created but you can also get this information from the CloudFormation console.

Navigate to your AWS account's console, search for CloudFormation to get the its console and click the "sam-app" stack for details on the stack, including the resources that were generated.

![Stack resources](https://raw.githubusercontent.com/wiki/jboursiquot/serverless-go-orchestration-on-aws-course/images/samapp-cf-resources.png)

## Exercise 1

The first hands-on exercise you must get through involves using the `sam` tool locally to create a basic project using the `go1.x` as your runtime.

Success Criteria

1. Use `sam` to create a sample project with Go as the runtime.
2. Start the API locally and either `curl` it or navigate to the endpoint in your browser.
3. Try modifying the `main.go` file that serves up the response and test the endpoint again to see the results.
4. Deploy the project to AWS Lambda and test the endpoint again using the API Gateway URL endpoint returned in the output of the stack deployment.