[https://github.com/gajoseph/aws-study/wiki] (home)

# SSM

### Get a paramter info 
     * aws ssm get-parameter --name "sharedusername" --with-decryption --region us-east-1 --query Parameter.Value --output=text
