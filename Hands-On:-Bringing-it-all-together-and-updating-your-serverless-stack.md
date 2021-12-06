With our template updated, we can modify our packaging process to account for the changes we’ve made and kick off an update.

First, we’ll modify our `Makefile` to ensure the new function gets compiled and packaged up for deployment. Modify the `Makefile` so that the `build` target now includes:

```
GOOS=linux GOARCH=amd64 go build -v -o ./build/saver ./cmd/saver
```

Since our Lambda function’s execution environment is 64 bit Amazon Linux (see [AWS Lambda Runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)), we want to build our executable for that architecture and OS. In Go, we do so using the `GOOS` and `GOARCH` environment variables during a `go build` invocation. All of our functions should be built with those parameters.

Now let’s also modify the `Makefile` so that the `zip` target also includes the new function:

```
@cd ./build && zip saver.zip saver
```

Both of those steps ensure that we build and zip the function for upload to S3 during the SAM deployment process. Lastly, we kickstart the whole process with:

```
$ make deploy
```

The `deploy` target will implicitly kick off the `package` step which will do `test`, `build`, and `zip` before packaging and deploying with the `sam` CLI tool. 

Let’s pop over to the AWS console to ensure our CloudFormation stack is in an `UPDATE_COMPLETE` state and if so, issue a new shoutout from our Slack workspace.

> Issue a shoutout. There might be a small delay due to cold starts if Lambda hasn't launched the `handler` function in a while.

With the callback having worked, we return to the console and navigate to the Step Functions interface where we can see what the last execution of our `shoutout-processor` state machine looks like. Click into the latest execution and hopefully it’s all green, indicating that everything worked as intended.

Let’s also confirm that we capture our shoutout as intended by navigating to the DynamoDB console and viewing the items in the `shoutouts` table. You should see the payload that we encoded back in the function code.

Let’s also pop over to the X-Ray service console to see what traces are being captured when our Lambda functions execute. By default, you’ll see a Service Map for the last 5 minutes. This means that any service that uses X-Ray for tracing will appear here as long as they’ve been active in the last 5 minutes. You can off course adjust the time frame using this dropdown (select drop down). Note how all of our functions appear as though they’ve each been invoked separately. In reality, they’re being invoked one after the other through the Step Functions state machine and hopefully this will be reflected at some point in the future when X-Ray and Step Functions are more tightly integrated. 

Click into any one of our functions and list out the traces which include startup time, execution time, and any errors or annotations that we’ve captured from our code.

Congrats, you’ve gone through an iteration of the build, test, and deploy process for a Lambda function.