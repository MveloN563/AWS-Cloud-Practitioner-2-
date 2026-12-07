# S3 Static Website

**Status:** Project write-up present in the original repository; add deployment evidence and confirm the current implementation status.

The original project notes describe hosting a static website with Amazon S3.

## Workflow described in the original notes

1. Create an S3 bucket with a globally unique name.
2. Review Block Public Access settings and understand the security implications before changing them.
3. Enable static website hosting.
4. Configure the index and error documents.
5. Configure access to the website content.
6. Upload the website files, such as `index.html`, stylesheets, and assets.
7. Test the S3 website endpoint.
8. Optionally consider CloudFront and HTTPS for a production-oriented design.

## Example bucket policy template

This is a public-read example, not a recommendation to make every bucket public. Use it only for an intentionally public static website and after reviewing the security requirements.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET/*"
    }
  ]
}
```

Replace `YOUR-BUCKET` with the actual bucket name only in your own environment. Do not commit account secrets or private data.

## Evidence to add

- Screenshot of the bucket's static website hosting configuration
- Screenshot of the website working in a browser
- Relevant HTML/CSS files, if they are yours to publish
- A short explanation of access configuration and security trade-offs
