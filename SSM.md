[https://github.com/gajoseph/aws-study/wiki] (home)

# SSM

### Get a paramter info 
     * aws ssm get-parameter --name "sharedusername" --with-decryption --region us-east-1 --query Parameter.Value --output=text

### Add a paramter info 
* aws ssm put-parameter --name "shared.dev_username" --type "String" --value "dev_app_id"  --profile=tepm--region=us-east-1
{
    "Version": 1
}

### Add a paramter info 
* aws ssm put-parameter --name "shared.dev_username" --type "SecureString" --value "dev_app_id"  --profile=tepm--region=us-east-1
{
    "Version": 1
}
