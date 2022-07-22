# AWS S3

## How to set up your AWS for sync ?

1. Select one region (for example : US East (N. Virginia), us-east-1)

2. Create S3 Bucket

3. Paste this CORS configuration in your bucket

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["HEAD", "GET", "PUT", "POST", "DELETE"],
    "AllowedOrigins": ["*"],
    "ExposeHeaders": ["ETag"]
  }
]
```

4. Go to Amazon Cognito console, create an Amazon Cognito identity pool, select "Javascript", and get your Identity Pool Id. Please make sure the region is same as the region of your S3 bucket.

```javascript
AWS.config.region = "{Your Region}"; // Region
AWS.config.credentials = new AWS.CognitoIdentityCredentials({
  IdentityPoolId: "{Your Identity Pool Id}",
});
```

5. Open IAM console, go to "Policies" and create a policy. Change {BUCKET_NAME} to your bucket name and paste this policy rules in Json tab.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:DeleteObject",
        "s3:GetObject",
        "s3:ListBucket",
        "s3:PutObject",
        "s3:PutObjectAcl"
      ],
      "Resource": ["arn:aws:s3:::{BUCKET_NAME}", "arn:aws:s3:::{BUCKET_NAME}/*"]
    }
  ]
}
```

6. Go to IAM "Roles", find "Cognito_xxxxxxxxxUnauth_Role" role and attach the policy you just created to this role.

Reference:

https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/s3-example-photos-view.html

https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/s3-example-photo-album.html



# Google Drive

## How to set up your own Google API for build?

1. Go To https://console.cloud.google.com and create a new project

2. Go to APIs & Services , Enable Google Drive API

3. Create Oauth client Id credentials, select Web application as Application type

4. Add RedirectURL on Authorised redirect URIs (You can get RedirectURL on Information Page)

5. Create credentials.ts with client Id and Secret at the root of the project directory
```typescript
export const clientId = 'xxxxxx';
export const clientSecret = 'xxxx';
```









