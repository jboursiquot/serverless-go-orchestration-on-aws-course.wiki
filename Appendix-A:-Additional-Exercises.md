## Proverbial

In 2015, Rob Pike (one of Go's creators) gave a talk at Gopherfest SV 2015 where he outlined what have become known as "Go Proverbs", a set of principles that every Go developer should keep in mind when working with the programming language.

These proverbs have been captured into the Go package [`github.com/jboursiquot/go-proverbs`](https://github.com/jboursiquot/go-proverbs) along with the links to the video where they're mentioned.

### Serve up some proverbs

Your goal is to write a serverless application that exposes a random proverb from the `go-proverbs` package.

Success Criteria:

1. Use SAM to initiate your project.
2. Use a Makefile (or your choice of tooling) to manage the steps involved in testing, building, packaging, and deploying your application (similar to the `Shoutout` project walkthrough).
3. Expose an API Gateway endpoint that can be queried at ` https://[some-api-gateway-id].execute-api.us-east-1.amazonaws.com/Prod/proverb/` to return a random proverb from the `go-proverb` package. Note that your AWS region may vary from the one specified here.

### Get it checked!

Once you've got your endpoint configured, you can submit it for evaluation to a "checker" endpoint (also written as a Lambda function and exposed via API Gateway):

```
$ curl https://l03g30xo66.execute-api.us-east-1.amazonaws.com/Prod/check?endpoint=https://[your-api-gateway-id].execute-api.us-east-1.amazonaws.com/Prod/proverb&name=[lastname] -i
```

The `-i` tells `curl` to output some detailed information about the request such as headers, etc. In the response you'll see what the "checker" has decided based on the response code:

- `400` means your request likely did not include all the required query string params (you need `endpoint` and `name`).
- `406` means your submission did not pass (possibly because the checker couldn't find values for the what's expected of a `Proverb`).
- `500` means something went wrong internally and some details should be in the response body.
- `202` means your submission was accepted.

> :bulb: Sample solution: [https://github.com/jboursiquot/proverbial](https://github.com/jboursiquot/proverbial). Want to know how the checker works? See the `cmd/checker` also in that project.

### Picking a Winner

Once all (or a few) endpoints pass and are checked in, the `Picker` (see `cmd/picker`) will be used to select a winner at random. What does the winner get? You'll have to wait at the end of the workshop to find out ;)

### Extra Credit

Turn your `proverbial` app into a Slack slash command.