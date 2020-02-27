[https://github.com/gajoseph/aws-study/wiki](https://github.com/gajoseph/aws-study/wiki)[aws-study](aws-study)

# SSM

### Get a paramter info 
     * aws ssm get-parameter --name "sharedusername" --with-decryption --region us-east-1 --query Parameter.Value --output=text
