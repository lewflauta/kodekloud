The Nautilus DevOps team is strategizing the migration of a portion of their infrastructure to the AWS cloud. Recognizing the scale of this undertaking, they have opted to approach the migration in incremental steps rather than as a single massive transition. To achieve this, they have segmented large tasks into smaller, more manageable units. This granular approach enables the team to execute the migration in gradual phases, ensuring smoother implementation and minimizing disruption to ongoing operations. By breaking down the migration into smaller tasks, the Nautilus DevOps team can systematically progress through each stage, allowing for better control, risk mitigation, and optimization of resources throughout the migration process.

For this task, create a security group under default VPC with the following requirements:

Name of the security group is datacenter-sg.

The description must be Security group for Nautilus App Servers

Add the inbound rule of type HTTP, with port range of 80. Enter the source CIDR range of 0.0.0.0/0.

Add another inbound rule of type SSH, with port range of 22. Enter the source CIDR range of 0.0.0.0/0.



Use below given AWS Credentials: (You can run the showcreds command on aws-client host to retrieve these credentials)
Console URL 	https://359732652957.signin.aws.amazon.com/console?region=us-east-1
Username 	kk_labs_user_625299
Password 	3cVsixmyOul^
Start Time 	Tue May 26 18:06:45 UTC 2026
End Time 	Tue May 26 19:06:45 UTC 2026


Notes:

    Create the resources only in us-east-1 region.

    To display or hide the terminal of the AWS client machine, you can use the expand toggle button as shown below:
    
```
aws ec2 create-security-group --group-name datacenter-sg --description "Security group for Nautilus App Servers" 



aws ec2 authorize-security-group-ingress \
    --group-id <your-group-id> \
    --ip-permissions IpProtocol=tcp,FromPort=80,ToPort=80,IpRanges="[{CidrIp=0.0.0.0/0}]" \
                     IpProtocol=tcp,FromPort=22,ToPort=22,IpRanges="[{CidrIp=0.0.0.0/0}]"
```


```
aws ec2 authorize-security-group-ingress --group-id sg-0f1d54c3c1e3e8287 --ip-permissions IpProtocol=tcp,FromPort=80,ToPort=80,IpRanges="[{CidrIp=0.0.0.0/0}]" IpProtocol=tcp,FromPort=22,ToPort=22,IpRanges="[{CidrIp=0.0.0.0/0}]"


{
    "Return": true,
    "SecurityGroupRules": [
        {
            "SecurityGroupRuleId": "sgr-004d9b35490e5bc47",
            "GroupId": "sg-0498d6e50cad79ab9",
            "GroupOwnerId": "359732652957",
            "IsEgress": false,
            "IpProtocol": "tcp",
            "FromPort": 80,
            "ToPort": 80,
            "CidrIpv4": "0.0.0.0/0",
            "SecurityGroupRuleArn": "arn:aws:ec2:us-east-1:359732652957:security-group-rule/sgr-004d9b35490e5bc47"
        },
        {
            "SecurityGroupRuleId": "sgr-019064209552eb403",
            "GroupId": "sg-0498d6e50cad79ab9",
            "GroupOwnerId": "359732652957",
            "IsEgress": false,
            "IpProtocol": "tcp",
            "FromPort": 22,
            "ToPort": 22,
            "CidrIpv4": "0.0.0.0/0",
            "SecurityGroupRuleArn": "arn:aws:ec2:us-east-1:359732652957:security-group-rule/sgr-019064209552eb403"
        }
    ]
}
```