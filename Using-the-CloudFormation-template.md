This step-by-step guide will take the reader through setting up Form on an AWS account, ready for demonstration.

# Prerequisites
- An AWS account
- An account with an SMTP service, such as MailerSend, or your government email servers

# Caveats
This template will create resources that either fall outside the AWS Free Tier, or will cause spending beyond the Free Tier.
Please ensure that you are able and authorized to pay for the spending incurred on AWS before proceeding to deploy.

In particular, the template will create:

- Dependencies on Fargate
- A DocumentDB cluster that uses two t3-medium instances (AWS Free Tier only provides enough compute hours per month for one)

Depending on usage patterns, you may also have to pay for network transfer data between your Form deployment and your users.

# Setting Up on AWS

TODO

# Next Steps
- In order for this to be considered ready for public access, we will have to add a trustworthy and easy-to-remember domain name. This is covered in another guide.