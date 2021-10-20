Uploading files like images, videos, pdfs or any kind of binary file to S3 Storage through an authenticated user and then accessing the same file with authenticated user. There are two ways to do this in serverless mode, as

```
1. API Gateway  ----->  Lambda Functions -------> S3
2. API Gateway  ----->  S3 
```

---

There can be a number of ways uploading files and managing them in S3, like
1. Pre-Signed URL Upload - https://aws.amazon.com/blogs/compute/uploading-to-amazon-s3-directly-from-a-web-or-mobile-application/


---
Use-Case
1. Admin can read and write on S3 in all buckets and all folders, full access across S3
2. Objects which are uploaded on S3 have 3 different access criteria - Public, Private or User
   1. Public - Object are publicly accessible  
   2. Private - Objects are available to an only a single user
   3. Users - Objects are available to specific user-pool 