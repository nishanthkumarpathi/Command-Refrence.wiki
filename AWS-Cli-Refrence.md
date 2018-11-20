# This Page will have all useful AWS Cli Commands

### List of All Instances with Name and Public IP for ap-south-1

`aws ec2 describe-instances --query 'Reservations[].Instances[].[PublicIpAddress,Tags[?Key==`Name`]| [0].Value]' --region ap-south-1`

### List of All Instances with Name and Public IP for us-east-1

`aws ec2 describe-instances --query 'Reservations[].Instances[].[PublicIpAddress,Tags[?Key==`Name`]| [0].Value]' --region us-east-1`