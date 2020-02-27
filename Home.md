Welcome to the aws-study wiki!

# AWS SNS Q
### Create a Topic using CLI
    * aws sns create-topic --name george-topic
### list All SNS topics
    * aws sns list-topics
### Delete a SNS topic
    * aws sns delete-topic --topic-arn arn:aws:sns:us-east-1:222222222:george-topic
### Delete list of SNS topics 
    * aws sns list-topics --query Topics[*].{id:TopicArn} --output text | xargs -I {} aws sns delete-topic --topic-arn {}
### SNS list subscriptions by list of topics 
    * aws sns list-topics --query Topics[*].{id:TopicArn} --output text | xargs -I {} aws sns list-subscriptions-by-topic --topic-arn {}
### SNS::Create email subscription 
    * aws sns subscribe --topic-arn:aws:sns:us-east-1:222222222:Gorge-topic--protocol email --notification-endpoint myemail@mydomain.com
### SNS::top:: publish message 
    * aws sns publish --topic-arn arn:aws:sns:us-east-2:222222222:george-topic --message "Hello World"