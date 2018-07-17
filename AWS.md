## Elastic Beanstalk

* `brew install awsebcli`

## Lambda

Initially: `npm install -g serverless`

Setup: `serverless create -t <template-name>`, e.g. `serverless create -t aws-nodejs`

## AppSync

> Serverless GraphQL interface to database, such as DynamoDB

AppSync is a managed back end that let's you focus on your GraphQL schema and less on server management and pipelining. It's great for interfacing with a database that it modified by and triggers existing lambdas because of its simplicity. The GUI helps you generate the queries, mutations, and subscriptions using the basic interfaces you provide it. It also allows you to execute your actions to ensure that you've configured it properly before you move from the GUI to your codebase.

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