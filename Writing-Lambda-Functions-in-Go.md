In this section, we’ll explore a couple of our Lambda functions to give you an idea of what’s typically involved.

Let’s open up `cmd/shouthandler/main.go` in our editor and focus on the `main()` function first:

```go
func main() {
	lambda.Start(handler)
}
```

We’re making use of the [AWS Lambda SDK for Go] here. Its `lambda` package has a `Start` function that accepts a `handler` interface. Anything we use as a handler must follow these rules:

- handler must be a function
- handler may take between 0 and two arguments.
- if there are two arguments, the first argument must satisfy the `context.Context` interface.
- handler may return between 0 and two arguments.
- if there are two return values, the second argument must be an error.
- if there is one return value it must be an error.

In our case, here’s what our handler looks like:

```go
func handler(request events.APIGatewayProxyRequest) (events.APIGatewayProxyResponse, error) {
	ctx := context.Background()

	cmd, err := parseCommand(ctx, request.QueryStringParameters)
	if err != nil {
		cmd, err = parseCommand(ctx, map[string]string{"text": "help"})
		if err != nil {
			log.Println(err)
			return events.APIGatewayProxyResponse{
				StatusCode: http.StatusBadRequest,
				Body:       err.Error(),
			}, nil
		}
	}

	rsp, err := cmd.execute(ctx)
	if err != nil {
		log.Println(err)
		return events.APIGatewayProxyResponse{
			StatusCode: http.StatusBadRequest,
			Body:       err.Error(),
		}, nil
	}

	if rsp == nil {
		return events.APIGatewayProxyResponse{
			StatusCode: http.StatusOK,
		}, nil
	}

	body, err := json.Marshal(rsp)
	if err != nil {
		log.Println(err)
		return events.APIGatewayProxyResponse{
			StatusCode: http.StatusInternalServerError,
		}, nil
	}

	headers := map[string]string{"Content-Type": "application/json"}
	return events.APIGatewayProxyResponse{
		Headers:    headers,
		Body:       string(body),
		StatusCode: http.StatusOK,
	}, nil
}
```

Our handler is designed to take in an incoming request that’s been proxied through our API Gateway. This means the incoming payload will be of type `events.APIGatewayProxyRequest`. In kind, our response must be of type `events.APIGatewayProxyResponse` so that API Gateway can complete the client’s request.

Inside of the function itself, we’re doing the work of parsing the Slack command itself to determine what the user’s intent is before formulating a response that we return as a JSON payload. When the user requests `help` or sends an unknown or bad command, this function will immediately return a  payload designed to give the user some usage hints. This is done synchronously. You can see this in `help.go` where in the `execute` method with the following signature:

```go
func (c *helpCommand) execute(ctx context.Context) (*shoutouts.SlackResponse, error) {
	...
}
```

Another important feature in that function is what it does with a request that represents an actual shoutout. Look at `cmd/shoutouthandler/shoutout.go` with the `execute` method:

```go
func (c *shoutoutCommand) execute(ctx context.Context) (*shoutouts.SlackResponse, error) {
	bs, err := json.Marshal(c.shoutout)
	if err != nil {
		return nil, fmt.Errorf("failed to marshal shoutout: %s", err)
	}

	in := sqs.SendMessageInput{
		MessageBody: aws.String(string(bs)),
		QueueUrl:    aws.String(getQueueURL()),
	}

	var res *shoutouts.SlackResponse

	if _, err := sqsClient.SendMessageWithContext(ctx, &in); err != nil {
		res = &shoutouts.SlackResponse{
			ResponseType: shoutouts.SlackResponseTypeEphemeral,
			Text:         "Uh oh. There was a problem sending your shoutout. Try again later.",
		}
		return res, fmt.Errorf("failed to publish shoutout: %s", err)
	}

	res = &shoutouts.SlackResponse{
		ResponseType: shoutouts.SlackResponseTypeEphemeral,
		Text:         "You sent a shoutout!",
	}

	return res, nil
}
```

We’re making use of the `sqs`package in the AWS Go SDK to put a message into a queue for another process to handle. I’ll leave you to explore the rest of the code in this Lambda function on your own. 

The next function we’ll look at is our `cmd/shoutoutprocessor/main.go` which handles picking up messages from a queue for processing. We start out in the same way with a `main()`that looks identical to the previous function we looked at. This time, the handler signature looks a little different:

```go
func handler(ctx context.Context, sqsEvent events.SQSEvent) error {
	for _, message := range sqsEvent.Records {
		log.Printf("Processing message %s | %s", message.MessageId, message.Body)

		in := sfn.StartExecutionInput{
			Input:           aws.String(message.Body),
			StateMachineArn: aws.String(getStateMachineARN()),
		}

		out, err := sfnClient.StartExecutionWithContext(ctx, &in)
		if err != nil {
			return fmt.Errorf("Failed to start state machine execution: %s", err)
		}

		log.Printf("Started State Machine execution | ARN: %s", *out.ExecutionArn)

	}

	return nil
}
```

Here, we’re expecting an `events.SQSEvent` as our second parameter because the processor is invoked by Lambda when there is one or more messages in pre-configured queue. How does Lambda know this? Well, recall back in our SAM template we had a function specification like this:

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

This resource defined our processor function with one event source, the SQS queue we also defined in the template. That is the same queue we feed shoutout requests into from the code we looked at in `cmd/handler/shoutout.go`.

The processor’s one job is to kick off a multi-step process that includes capturing the shoutout data, collecting some metrics, and finally executing a callback to the remote Slack service, relaying a response to the user that originated the request. We’ll dive deeper into this orchestration a bit later. Right now though, it’s time for you to write a Lambda function of your own.