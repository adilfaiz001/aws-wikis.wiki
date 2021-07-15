Uploading files like images, videos, pdfs or any kind of binary file to S3 Storage through an authenticated user and then accessing the same file with authenticated user. There are two ways to do this in serverless mode, as

```
1. API Gateway  ----->  Lambda Functions -------> S3
2. API Gateway  ----->  S3 
```

Lets deep dive into these ways to explore,