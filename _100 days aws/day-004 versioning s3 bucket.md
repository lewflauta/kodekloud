Data protection and recovery are fundamental aspects of data management. It's essential to have systems in place to ensure that data can be recovered in case of accidental deletion or corruption. The DevOps team has received a requirement for implementing such measures for one of the S3 buckets they are managing.

The s3 bucket name is `devops-s3-27338`, enable `versioning` for this bucket.  
  

  

Use below given **AWS Credentials:** (You can run the `showcreds` command on `aws-client` host to retrieve these credentials)

|Console URL|[https://438147413207.signin.aws.amazon.com/console?region=us-east-1](https://438147413207.signin.aws.amazon.com/console?region=us-east-1)|
|---|---|
|Username|kk_labs_user_742229|
|Password|s%Nh^B9LrJbs|
|Start Time|Thu May 28 03:34:00 UTC 2026|
|End Time|Thu May 28 04:34:00 UTC 2026|

  
`Notes:`

- Create the resources only in `us-east-1` region.
- To `display` or `hide` the terminal of the AWS client machine, you can use the expand toggle button as shown below:\n

---
doc
## Using the AWS CLI

The following example enables versioning on an S3 general purpose bucket.

``aws s3api put-bucket-versioning --bucket `amzn-s3-demo-bucket1` --versioning-configuration Status=Enabled``
			

The following example enables S3 Versioning and multi-factor authentication (MFA) delete on a bucket for a physical MFA device. For physical MFA devices, in the `--mfa` parameter, pass a concatenation of the MFA device serial number, a space character, and the value that is displayed on your authentication device.

``aws s3api put-bucket-versioning --bucket `amzn-s3-demo-bucket1` --versioning-configuration Status=Enabled,MFADelete=Enabled --mfa "`SerialNumber 123456`"``

The following example enables S3 Versioning and multi-factor authentication (MFA) delete on a bucket for a virtual MFA device. For virtual MFA devices, in the `--mfa` parameter, pass a concatenation of the MFA device ARN, a space character, and the value that is displayed on your authentication device.

``aws s3api put-bucket-versioning --bucket `amzn-s3-demo-bucket1` --versioning-configuration Status=Enabled,MFADelete=Enabled --mfa "arn:aws:iam::`account-id`:mfa/root-account-mfa-device `123789`"``

###### Note

Using MFA delete requires an approved physical or virtual authentication device. For more information about using MFA delete in Amazon S3, see [Configuring MFA delete](https://docs.aws.amazon.com/AmazonS3/latest/userguide/MultiFactorAuthenticationDelete.html).

For more information about enabling versioning using the AWS CLI, see [put-bucket-versioning](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3api/put-bucket-versioning.html) in the _AWS CLI Command Reference_.