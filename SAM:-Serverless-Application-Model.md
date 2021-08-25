Serverless Application Model 
-
### Pre-requisite 
1. Install AWS CLI
2. Install SAM CLI
3. Install Docker - For local development and debugging

### SAM 
[What is SAM ?](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)

### SAM Specification
**Template Anatomy**

**Resource Type**

### SAM Template 
Source - [Deep Dive into AWS SAM](https://www.youtube.com/watch?v=CIdUU6rNdk4)

- Templates Structure
![image](https://user-images.githubusercontent.com/13364400/130853348-4362377e-5517-4193-877a-1ec55866536a.png)

- AWS SAM Capabilities
![image](https://user-images.githubusercontent.com/13364400/130853967-f69a8957-cb65-4078-92a8-bd0989c51bd1.png)

- AWS Lambda 
![image](https://user-images.githubusercontent.com/13364400/130854059-10665ed0-4f34-454d-aad3-25b911ec44f8.png)

- AWS API Gateway
![image](https://user-images.githubusercontent.com/13364400/130854141-2645ae94-1e71-46ee-82fa-da40c2c8c75d.png)

- Sample Workflow - Parameters, Mappings, Lambda, Api Gateway
![image](https://user-images.githubusercontent.com/13364400/130854337-82203308-920b-4279-abd9-2a4f0298c449.png)
![image](https://user-images.githubusercontent.com/13364400/130854518-a224d616-7a4f-4021-9a69-87e2860f1a61.png)


### Building Reusable Templates
Source - [Mastering the AWS Serverless Application Model ](https://www.youtube.com/watch?v=QBBewrKR1qg&list=WL&index=5&t=591s)
![image](https://user-images.githubusercontent.com/13364400/130847559-071f461a-1bea-4682-8429-4033c2a34b67.png)

- Using Parameters, we can define variables to pass on the building state of the template to pass on specific or default value at run time 
![image](https://user-images.githubusercontent.com/13364400/130847981-6da73646-c2f2-4da7-b270-53b76ab7ce9e.png)

- Using Pseudo Parameters
![image](https://user-images.githubusercontent.com/13364400/130848820-58a70d0d-65ee-4d65-b960-7aa8f2278de2.png)

- Intrinsic Functions 
![image](https://user-images.githubusercontent.com/13364400/130848951-c9a36d8d-b1e2-42fc-9c3c-86be6cc9de0c.png)

- Example 
![image](https://user-images.githubusercontent.com/13364400/130849040-9b81aed3-6b7a-4ee4-924a-3f9c6286f9c2.png)

### Multi-Environment and Staging 
Sources
- [Article](https://sgarcez.medium.com/managing-multi-environment-serverless-architecture-using-aws-an-investigation-6cd6501d261e)
- [Github Discussion Issue](https://github.com/aws/serverless-application-model/issues/198)

**API Gateway**  
AWS offers powerful ways to handle different versions of the same API Gateway resource through the use of ‘stages’. Here’s what the documentation has to say:
Stages enable robust version control of your API. For example, you can deploy an API to a test stage and a prod stage, and use the test stage as a test build and use the prod stage as a stable build. After the updates pass the test, you can promote the test stage to the prod stage. The promotion can be done by redeploying the API to the prod stage or updating a stage variable value from the stage name of test to that of prod.

The stage variables mentioned in the quote above allow you to use the API with different configurations for every stage. For instance you could use different Lambda function ARNs or pass configuration values to the functions. Again the official documentation provides further detail.

**Lambda**  
Lambda functions themselves have their own concept of versioning. Another look at the official documentation reveals the following:
Aliases enable you to abstract the process of promoting new Lambda function versions into production from the mapping of the Lambda function version and its event source.
…
In contrast, instead of specifying the function ARN, suppose that you specify an alias ARN in the notification configuration (for example, PROD alias ARN). As you promote new versions of your Lambda function into production, you only need to update the PROD alias to point to the latest stable version. You don’t need to update the notification configuration in Amazon S3.
With aliases you gain fine grained control over promoting new Lambda versions to specific stages. One caveat worth noting — since Lambda functions are immutable once published you may want to look into how this affects environment specific configurations such as database strings and other parameters