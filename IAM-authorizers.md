https://serverless.com/framework/docs/providers/aws/events/apigateway/#http-endpoints-with-aws_iam-authorizers


Custom Authorizers allow you to run an AWS Lambda Function before your targeted AWS Lambda Function. This is useful for Microservice Architectures or when you simply want to do some Authorization before running your business logic.

You can enable Custom Authorizers for your HTTP endpoint by setting the Authorizer in your http event to another function in the same service, as shown in the following example:

`functions:`
  `create:`
    `handler: posts.create`
    `events:`
      `- http:`
          `path: posts/create`
          `method: post`
          `authorizer: authorizerFunc`
  `authorizerFunc:`
    `handler: handler.authorizerFunc`

Or, if you want to configure the Authorizer with more options, you can turn the authorizer property into an object as shown in the following example:

`functions:`
  `create:`
    `handler: posts.create`
    `events:`
      `- http:`
          `path: posts/create`
          `method: post`
          `authorizer:`
            `name: authorizerFunc`
            `resultTtlInSeconds: 0`
            `identitySource: method.request.header.Authorization`
            `identityValidationExpression: someRegex`
            `type: token`
  `authorizerFunc:`
    `handler: handler.authorizerFunc`

If the Authorizer function does not exist in your service but exists in AWS, you can provide the ARN of the Lambda function instead of the function name, as shown in the following example:

`functions:`
  `create:`
    `handler: posts.create`
    `events:`
      `- http:`
          `path: posts/create`
          `method: post`
          `authorizer: xxx:xxx:Lambda-Name`

Or, if you want to configure the Authorizer with more options, you can turn the authorizer property into an object as shown in the following example:

`functions:`
  `create:`
    `handler: posts.create`
    `events:`
      `- http:`
          `path: posts/create`
          `method: post`
          `authorizer:`
            `arn: xxx:xxx:Lambda-Name`
            `resultTtlInSeconds: 0`
            `identitySource: method.request.header.Authorization`
            `identityValidationExpression: someRegex`

You can also use the Request Type Authorizer by setting the type property. In this case, your identitySource could contain multiple entries for your policy cache. The default type is 'token'.

`functions:`
  `create:`
    `handler: posts.create`
    `events:`
      `- http:`
          `path: posts/create`
          `method: post`
          `authorizer:`
            `arn: xxx:xxx:Lambda-Name`
            `resultTtlInSeconds: 0`
            `identitySource: method.request.header.Authorization, context.identity.sourceIp`
            `identityValidationExpression: someRegex`
            `type: request`

You can also configure an existing Cognito User Pool as the authorizer, as shown in the following example with optional access token allowed scopes:

`functions:`
  `create:`
    `handler: posts.create`
    `events:`
      `- http:`
          `path: posts/create`
          `method: post`
          `authorizer:`
            `arn: arn:aws:cognito-idp:us-east-1:xxx:userpool/us-east-1_ZZZ`
            `scopes:`
              `- my-app/read`

If you are using the default lambda-proxy integration, your attributes will be exposed at event.requestContext.authorizer.claims.

If you want more control over which attributes are exposed as claims you can switch to integration: lambda and add the following configuration. The claims will be exposed at events.cognitoPoolClaims.

`functions:`
  `create:`
    `handler: posts.create`
    `events:`
      `- http:`
          `path: posts/create`
          `method: post`
          `integration: lambda`
          `authorizer:`
            `arn: arn:aws:cognito-idp:us-east-1:xxx:userpool/us-east-1_ZZZ`
            `claims:`
              `- email`
              `- nickname`