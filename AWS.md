## Elastic Beanstalk

* `brew install awsebcli`

## Lambda

Initially: `npm install -g serverless`

Setup: `serverless create -t <template-name>`, e.g. `serverless create -t aws-nodejs`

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

1. Make changes and experiment with queries in online GUI
2. Run `awsmobile push`