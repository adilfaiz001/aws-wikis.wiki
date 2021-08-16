### Source
- [AWS Cognito - Docs](https://aws.amazon.com/cognito/dev-resources/)
- [What is cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)

Amazon Cognito provides authentication, authorization, and user management for your web and mobile apps. Your users can sign in directly with a user name and password, or through a third party such as Facebook, Amazon, Google or Apple.  
The two main components of Amazon Cognito are user pools and identity pools. User pools are user directories that provide sign-up and sign-in options for your app users. Identity pools enable you to grant your users access to other AWS services. You can use identity pools and user pools separately or together.  

![Pool And Identity](https://user-images.githubusercontent.com/13364400/125995705-9b236bec-a616-48a4-9cc6-5e22ddf18539.png)  
_User Pool and Identity Workflow_  

Amazon Cognito is compliant with SOC 1-3, PCI DSS, ISO 27001, and is HIPAA-BAA eligible.

### Process - User Pool
1. Create a user-pool, which stores the users account
2. User-pool signup policy allows to make user from signup themselves or create user from administrator.
3. Steps of user-pool creation are as follows([steps](https://docs.aws.amazon.com/cognito/latest/developerguide/getting-started-with-cognito-user-pools.html))
> 



### AWS Amplify - Authorization/Authentication 
Source  
- [Docs](https://docs.amplify.aws/)
- [Amplify - Authentication](https://docs.amplify.aws/lib/auth/getting-started/q/platform/js)  

Using AWS Amplify CLI to setup Cognito on web, mobile applications and use AWS Amplify framework to build client side to authenticate and authorize using Cognito user-pool and identity-pool  