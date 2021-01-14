Serverless applications are more than just functions. The typical serverless application reacts to events from other parts of the infrastructure and needs access to additional resources such as databases and APIs. It is ill-advised to manually handle this setup and configuration. Effectively managing these concerns requires tooling and that’s where the AWS [Serverless Application Model](https://aws.amazon.com/serverless/sam/) or SAM comes in.

> [Installing the SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html)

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

> This training is based on SAM CLI version 1.15.0. The exact invocation or output may differ depending on your installed version.

```
$ sam init --name samapp --runtime go1.x --package-type Zip --app-template hello-world
Cloning app templates from https://github.com/awslabs/aws-sam-cli-app-templates.git

-----------------------
Generating application:
-----------------------
Name: samapp
Runtime: go1.x
Dependency Manager: mod
Application Template: hello-world
Output Directory: .

Next steps can be found in the README file at ./samapp/README.md
```

```
$ tree samapp

samapp
├── Makefile
├── README.md
├── hello-world
│   ├── go.mod
│   ├── main.go
│   └── main_test.go
└── template.yaml

1 directory, 6 files
```

> :information_source: You may not have the `tree` command. If you're on a Mac and use Homebrew, install it with `brew install tree`.

```
$ cat template.yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: >
  samapp

  Sample SAM Template for samapp

# More info about Globals: https://github.com/awslabs/serverless-application-model/blob/master/docs/globals.rst
Globals:
  Function:
    Timeout: 5

Resources:
  HelloWorldFunction:
    Type: AWS::Serverless::Function # More info about Function Resource: https://github.com/awslabs/serverless-application-model/blob/master/versions/2016-10-31.md#awsserverlessfunction
    Properties:
      CodeUri: hello-world/
      Handler: hello-world
      Runtime: go1.x
      Tracing: Active # https://docs.aws.amazon.com/lambda/latest/dg/lambda-x-ray.html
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

The `aws-sam-cli` tool allows you to test your Lambda functions locally by leveraging Docker to execute your function code in a Lambda-like environment. Let's see how this works.

```
$ sam local --help
Usage: sam local [OPTIONS] COMMAND [ARGS]...

  Run your Serverless application locally for quick development & testing

Options:
  --help  Show this message and exit.

Commands:
  generate-event  You can use this command to generate sample...
  invoke          Invokes a local Lambda function once.
  start-api       Sets up a local endpoint you can use to test your API.
                  Supports hot-reloading so you don't need to restart this
                  service when you make changes to your function.
  start-lambda    Starts a local endpoint you can use to invoke your local
                  Lambda functions.
```

Based on the help documentation provided for `sam local`, the `start-api` command is what we'll need in order to emulate the API Gateway proxy that triggers the `HelloWorldFunction` defined in the SAM template. Before we can start a local API to interact with we'll need to build the app. The `Makefile` produced by the `sam` CLI has a default target that does just that:

```
$ make
sam build
Building codeuri: hello-world/ runtime: go1.x metadata: {} functions: ['HelloWorldFunction']
Running GoModulesBuilder:Build

Build Succeeded

Built Artifacts  : .aws-sam/build
Built Template   : .aws-sam/build/template.yaml

Commands you can use next
=========================
[*] Invoke Function: sam local invoke
[*] Deploy: sam deploy --guided
```

Not we can start our local server:

```
$ sam local start-api
Mounting HelloWorldFunction at http://127.0.0.1:3000/hello [GET]
You can now browse to the above endpoints to invoke your functions. You do not need to restart/reload SAM CLI while working on your functions, changes will be reflected instantly/automatically. You only need to restart SAM CLI if you update your AWS SAM template
2020-11-05 10:28:26  * Running on http://127.0.0.1:3000/ (Press CTRL+C to quit)
```

> :hourglass_flowing_sand: Note that the first time you do this, the `lambci/lambda:go1.x` Docker container image will have to be downloaded and can take some time.

Let's now test this endpoint by using `curl`.

```
$ curl localhost:3000/hello
Hello, 71.121.240.113
```

This demonstrates how you can test certain aspects of your Lambda-based development locally. That said, the tooling is still a work in progress, and not every service is supported for local development. This means that ultimately, you'll want to actually deploy and test against a dev or staging environment as part of the production readiness workflow.

> Stay up to date on aws-sam-cli's development here: https://github.com/awslabs/aws-sam-cli.

In this course, we have deliberately chosen to write and test our Go code by mocking external dependencies such as SQS and DynamoDB for two reasons: 1) good idiomatic Go code leverages interfaces to work with dependencies and 2) there are still too many hurdles associated with developing serverless software locally to make the experience as smooth as it should be despite recent advances. That will certainly change in the future.

Complete the exercise below before moving on to the next section on deployment.

## Exercise 1

The first hands-on exercise you must get through involves using the `sam` tool locally to create a basic project using the `go1.x` as your runtime.

Success Criteria

1. Use `sam` to create a sample project with Go as the runtime.
2. Start the API locally and either `curl` it or navigate to the endpoint in your browser.
3. Try modifying the `main.go` file that serves up the response and test the endpoint again to see the results.