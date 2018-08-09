## Elastic Beanstalk

* `brew install awsebcli`

## Lambda

> Simple, event-triggered server that autoscales and will turn off when not in use to save money

Initially: `npm install -g serverless`

Setup: `serverless create -t <template-name>`, e.g. `serverless create -t aws-nodejs`

## AppSync

> Serverless GraphQL interface to database, such as DynamoDB

* **What**: back end API that helps you focus on your GraphQL schema by connecting it to your database and syncing changes
* **Why**: if you need a simple back end that directly interfaces with your database, especially if your database is modified by and triggers existing lambdas for more complicated tasks
* **How**: a GUI helps you generate the queries, mutations, and subscriptions using the basic interfaces you provide it. It also allows you to test out your actions to ensure that you've configured it properly before you move from working on the GUI to your codebase.

Note: subscriptions only subscribe to internal mutations. To subscribe to DynamoDB changes that occur outside of AppSync, you need to do something funky.

## Cognito

Managed login. Each application can use a separate user pool to authorize your users.

After you create your user pool, you cannot modify the attributes you've initially selected. To add more, you need to add a custom attribute. To reference custom attributes, you must prefix the name of your attribute with `custom:`. For example, if there is an attribute named `location`. You will reference it under `user.attributes[custom:location]`.

If you have an API that needs to access resources protected by Cognito User Pools, you need to [do something funky](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html).

## Amplify

> Great way to get an app up and running very quickly, but it is very difficult to reconfigure certain AWS features after the fact.

It comes with a number of great features:

* Cognito: login (with built-in form)
* AppSync: GraphQL synchronization with back-end
* S3: storage for files (with built-in uploader)
* Analytics
* Database: DynamoDB
* Cacheing
* **MOAR!**

The downside is that features will be auto-generated, which means you won't always be able to configure them. Some of the issues I ran into:

* Services may be generated in your default region as opposed to the region of your configuration
* Very difficult to change Cognito, such as removing SMS confirmation

### GraphQL Client

1. Make changes and experiment with queries in online AppSync GUI
2. Run `awsmobile push`