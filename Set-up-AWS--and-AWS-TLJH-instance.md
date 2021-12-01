## Get an AWS account.

1. First you'll need an AWS account.  Record your username and the 12-digit account id. You'll use the 12 digit number in other places.  All the set-up is easy, just follow all the instructions on this link.

    The free tier for an E2C instance gets you 750 hours per month of t2.micro. Seems like it runs unless you shut down your instance. From the AWS console, you can go to billing (upper right under your username) and scroll down to see how many hours you have used.

## Install TLJH (The Littlest Jupyter Hub) on a EC2 instance

I followed these instructions to install The Littlest Jupyter Hub on AWS. There were a few steps but it was all easy to follow.
http://tljh.jupyter.org/en/latest/install/amazon.html

Now you'll have your EC2 instance. I used t2.micro

## AWS Dashboard

Once you have things set-up, you can login to AWS and see the instances that you have running.  The instances are set up on EC2 (virtual servers). I set my instances up on us-west-2. You will see the EC2 service listed on your AWS dashboard, but if you don't, you can get to it from here:
https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2

Key thing that I have had to use is rebooting my instance. I KEEP crashing it and having to reboot, constantly. Then it takes 10-15 min for the JupyterHub to come back online.


## Setting up AWS IAM user.

*I haven't used this yet*

After set-up, you can sign into your AWS account here. You'll want to go to the EC2 services to get your instances.
https://signin.aws.amazon.com/signin

AWS says you shouldn't use your root account for normal admin. You should set up an IAM user.
https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#id_users_create_console
Follow instructions above. It is fairly self-explanatory. I set my IAM account for Admin Access. Sign in to the AWS Management Console and open the IAM console at  https://console.aws.amazon.com/iam/
I haven't actually tried using my IAM account yet. It keeps complaining so I have to go back and log in as root.

You can access the AWS console with
 https://<12-digit-account-id>.signin.aws.amazon.com/console