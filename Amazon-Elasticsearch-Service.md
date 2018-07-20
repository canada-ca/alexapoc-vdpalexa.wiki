# Amazon Elasticsearch Service (es)

## Notes

- **It has been discovered that es is, by nature, expensive. An cost-effective alternative should be sought out.**

## Permissions

**Note**: In order to configure es your account may require the following permissions
- iam:ListPolicies
- iam:CreateServiceLinkedRole
- iam:CreateRole
- iam:AttachRolePolicy
- iam:PutRolePolicy
- iam:DeleteRolePolicy
- iam:UpdateAssumeRolePolicy
- iam:CreatePolicy

## Resources

- [Loading Streaming Data into Amazon ES from Amazon DynamoDB](https://docs.aws.amazon.com/elasticsearch-service/latest/developerguide/es-aws-integrations.html#es-aws-integrations-dynamodb-es)
- [Indexing Amazon DynamoDB Content with Amazon Elasticsearch Service Using AWS Lambda
](https://aws.amazon.com/blogs/compute/indexing-amazon-dynamodb-content-with-amazon-elasticsearch-service-using-aws-lambda/)
- [NPM package for a Lambda script to steam items from DynamoDB to es](https://www.npmjs.com/package/dynamodb-to-elasticsearch)