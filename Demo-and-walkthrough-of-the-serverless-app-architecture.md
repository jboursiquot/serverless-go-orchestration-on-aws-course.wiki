Imagine you work on a team where the norm is to give each other shoutouts for exemplifying your organization’s core values. For example, you might send a “Innovative Thinking” shoutout to a co-worker for coming up with a brilliant idea, or you might receive a “Team First” shoutout for helping a teammate finish a feature so that the entire team succeeds.

Your team uses Slack for its day-to-day communication and makes use of several third-party app integrations already as part of its workflow. You come up with the idea of making the act of giving a shoutout just as easy to incorporate into your team’s workflow by creating a Shoutouts Slack app that can be triggered as a slash command from your team’s workspace. Let’s see a demo of the app in action.

1. We’ll open Slack and navigate to a channel. As a slash command, our slack app can be used from any channel.
2. To trigger the command, we type `/shoutout`.
3. At this point, if we submit the command by hitting `Enter` the command is sent to our application. Since that’s not enough information to capture a real shoutout, we respond to the user by sending back some help information.
4. There might be a noticeable wait here which demonstrates the “cold start” time associated with launching Lambda functions under certain conditions. We’ll come back to that.
5. A user can also get this same help information by entering `/shoutout help` as indicated in the command listing that we respond with.
6. Our `help` indicates that sending a shoutout requires specifying a user, an abbreviation of a core value, and a comment describing what they did to earn this praise.
7. Before we can properly send the shoutout, we need to know the core value and its abbreviation. Following the instructions from our `help` listing, we issue the command `/shoutout values`.
8. Our teammate Alexie recently presented a well thought-out plan to replace a complicated and expensive legacy data processing pipeline with simpler and cheaper serverless technologies. You were very impressed by this and want to give her a shoutout. Let’s try it out.
9. We type in `/shoutout`, add Alexie’s username `@Alexie`, add the core value abbreviation, in this case `IT` for “Innovative Thinking”, and lastly, we add a brief comment `Coming up with a great plan to simplify our data pipeline and reduce its cost through the use of serverless technologies.` We’ll then go ahead and submit this.
10.  The application acknowledges receipt of the instruction and sends a message back and into the channel for all to see. You’ve just issued your first shoutout.

Now that we’ve seen the Shoutouts Slack application in action, let’s take a step back and look at its architecture using this diagram.

![Shoutouts Architecture](https://raw.githubusercontent.com/wiki/jboursiquot/serverless-go-orchestration-on-aws-course/images/Shoutouts.png)

Let’s walk through it together:
1. The Slack client is where we issue commands from. It can be the desktop or mobile version.
2. Our `/shoutout` command gets installed into the Slack workspace after we configure the application in the Slack Developer dashboard which we’ll use later on as well.
3. When a user issues a command with our slash command, that instruction travels from the client to Slack’s backend which then relays that request over to an endpoint that we specify during the Slack app configuration process.
4. That endpoint is our serverless infrastructure’s entry point. It is an AWS API Gateway that takes an HTTP POST request from Slack and through AWS Lambda, invokes one of our functions, depicted as `ShoutoutHandler` here. 
5. `ShoutoutHandler`’s job is to validate the incoming command from the user. It is the one that decides if the user has requested something that makes sense for the system or if it should send back some help.
6. The more important task that `ShoutoutHandler` takes care of however is to assemble a `JSON` payload representing a `shoutout` and enqueueing it for another process to handle.
7. Using an SQS queue here is part of our decoupling and orchestration strategy. It allows `ShoutoutHandler` to offload the multiple steps involved in capturing a shoutout and to have the single purpose of validating incoming shoutout requests and replying with help as needed. In addition, using SQS here means that if for whatever reason one of the steps involved in processing a shoutout fails, the payload stays in the queue and can be processed again once we fix things. No data is lost.
8. With payloads in the queue, Lambda invokes the `ShoutoutProcessor` to handle them in batches.
9. For each `shoutout`, the `ShoutoutProcessor` will need to trigger a workflow which involves capturing the shoutout in a DynamoDB table, collecting some metrics based on the contents of the shoutout, and finally, perform a callback to the Slack service in order to relay a confirmation to the user. This is where AWS Step Functions comes in to help us orchestrate this workflow using a state machine.

Now that we’ve looked at the architecture of the application and seen it in action firsthand, it’s time to talk about how we assemble these pieces together.