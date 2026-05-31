```
aws ec2 create-key-pair \
    --region us-east-1 \
    --key-name devops-kp \
    --key-type rsa \
    --query 'KeyMaterial' \
    --output text > devops-kp.pem

aws ec2 describe-key-pairs --key-names devops-kp --region us-east-1
```
