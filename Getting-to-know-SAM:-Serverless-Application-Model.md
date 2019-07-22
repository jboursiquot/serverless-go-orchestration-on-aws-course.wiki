Serverless applications are more than just functions. The typical serverless application reacts to events from other parts of the infrastructure and needs access to additional resources such as databases and APIs. It is ill-advised to manually handle this coordination. Efficiently managing these configuration concerns requires tooling and that’s where the AWS [Serverless Application Model](https://aws.amazon.com/serverless/sam/) or SAM comes in.

AWS SAM is an open-source framework you can use to define your serverless application stack. It is comprised of a template specification and a command line tool. The template specification is an extension of [CloudFormation](https://aws.amazon.com/cloudformation/), AWS’ infrastructure provisioning and management tool. An example SAM template looks like the following:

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

The SAM CLI tool makes handling the generation and validation of your SAM templates easier. It also provides a local Lambda-like environment you can use to test your functions locally before deploying them to the cloud. It wraps a few of the AWS CLI commands that use CloudFormation to package and deploy your applications as well. Invoking the SAM CLI tool looks like this:

```
$ sam init --runtime go1.x --name myproject
[+] Initializing project structure...
[SUCCESS] - Read myproject/README.md for further instructions on how to proceed
[*] Project initialization is now complete
```

```
$ cd myproject

$ tree .
.
├── Makefile
├── README.md
├── hello-world
│   ├── main.go
│   └── main_test.go
└── template.yaml

1 directory, 5 files
```
> :information_source: You may not have the `tree` command. If you're on a Mac and use Homebrew, install it with `brew install tree`.
```
$ cat template.yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: >
  myproject

  Sample SAM Template for myproject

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

This default `template.yaml` file generated sets up some boilerplate to demonstrate how to declare functions and supporting resources. We won’t go through this one in detail but instead walk through our own piece by piece for the application we’re building.