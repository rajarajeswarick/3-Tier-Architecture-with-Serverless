# 3-Tier-Architecture-with-Serverless
Describing 3-Tier Architecture using Serverless
<img width="960" height="806" alt="image" src="https://github.com/user-attachments/assets/d8954e0c-7129-4c37-90e5-e387cf5c175c" />

Static Content such as HTML stored in Amazon S3 Bucket.
Content exposed ueing Amzon CloudFront, user can access the webpage using CloudFront.
When the user fills a form or click button that needs business logic, interaction with Databse then the content is Dynamic Content.
Now API is called to GET/POST/DELETE data and the API will be hosted on API Gateway.
The business logic will be executed in AWS Lambda, interacts with the Database.
Components S3, CloudFront, API Gateway, Lambda and Aurora are inherently highly available and managed by AWS.
