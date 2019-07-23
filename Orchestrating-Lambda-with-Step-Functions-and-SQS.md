In this section, we’ll take a closer look at how we orchestrate Lambda functions using Step Functions and SQS. In the last section, we wrote and tested our shoutout-saving function but haven’t included it as part of our application stack yet. Let’s do that now.

Open up the `deploy/sam.yaml` template and modify it to include this function resource:

```yaml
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
```

Most of this should look familiar by now. In order to leverage this function however, we need to include it in our existing state machine that processes incoming shoutouts. Let’s see what it looks like now:

```yaml
 StateMachine:
    Type: AWS::StepFunctions::StateMachine
    Properties:
      StateMachineName: shoutout-processor
      DefinitionString: !Sub
        |-
        {
          "Comment": "Processes an incoming payload from the Shoutout Slack Slash command.",
          "StartAt": "metrics",
          "Version": "1.0",
          "TimeoutSeconds": 90,
          "States":
          {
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
```

Step Functions state machines uses the [Amazon States Language (ASL)](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-amazon-states-language.html) to define steps and how the outputs of these steps flow as inputs to subsequent steps. Each step defines a resource to engage in the completion of the step which can be a Lambda function, a long-running process referred to as an “Activity” which polls for work, or one of several other integrations with AWS services. 

In the above definition, our state machine starts at the “metrics” state which is a task that uses the `ShoutoutMetricsFunction`resource we have already defined in the SAM template. The “metrics” state indicates that once it is complete the next state to move to is the “callback” state where here again another Lambda function resource is involved in completing the task. The “callback” state is where the state machine ends however, which makes sense since that is the step where we call on Slack to respond to the user with some indication of success or failure about the capture of their shoutout.

So where then do we put our saving behavior? We could put it after _metrics_ and before _callback_ and that would be fine. Our architecture diagram did indicate that the save to DynamoDB came as the first step in the state machine however. Let’s edit our state machine’s definition to make use of this function according to the architecture diagram now. Update the state machine’s definition to that it now looks similar to this:

```yaml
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
```

Note that we’ve added the `save` step in the list of _States_. The positioning of the `save` step alone isn’t enough to tell the Step Functions that it should be the first step and we must also update the _StartsAt_ attribute of the state machine to indicate as much. This now puts our new function in the processing pipeline for a shoutout.

What triggers this state machine? That’s the job of `ShoutoutProcessor`, the function whose code and SAM template definition we looked at a couple of sections ago. 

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

This processor picks up the messages that `ShoutoutHandler` drops in the SQS queue and in turn triggers the execution of the state machine, passing in the shoutout payload which in turn becomes the input to the first step (_save_) of the state machine.

In the next section, we’ll bring it all together and deploy our updated stack to AWS.