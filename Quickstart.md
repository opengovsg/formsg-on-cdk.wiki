If you are in a hurry and want a quick rundown of how to set this up, follow these instructions.

**NOTE:** This quick start uses the quick create CloudFormation page from Amazon Web Services, 
which is distinct from the page flow used in the more detailed guide.

# Getting Started

- Obtain an account with an SMTP service. This could be a SaaS provider like SendGrid, Postmark or MailerSend,
  or an email account provided by your systems administrator.
- Visit this [quick create page](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home#/stacks/quickcreate?templateURL=https%3A%2F%2Fformsg-on-cdk.s3.ap-southeast-1.amazonaws.com%2Findex.yml).  
![quickstart-1](https://github.com/user-attachments/assets/26a92d66-9c22-4bb6-8850-31249d831b72)

  Note that this quick create page will create the CloudFormation stack in the ap-southeast-1 region.  
  If you wish to create this in a different region, edit the page URL accordingly.

- Fill up the form with the following details:
  - SMTP credentials  
![quickstart-2](https://github.com/user-attachments/assets/8bede3fa-c9cd-4a91-82cc-58357e114c3f)
  - The full and short name of the first agency to create accounts for in the application, as well as the domain used for emails  
![quickstart-1](https://github.com/user-attachments/assets/96e96a71-4a54-4466-8b14-61ee010efac6)
- Check `I acknowledge that AWS CloudFormation might create IAM resources.`
- Tap `Create Stack`, then wait for 15-20 minutes.


# Resources
The latest CloudFormation template can be found on S3 via Go.gov.sg, via the following link:  

https://go.gov.sg/form-cdk-cloudformation

This is the same template that is used in the quick create page used in this guide.

The CloudFormation template can also be found in the assets of each formsg-on-cdk [release](https://github.com/opengovsg/formsg-on-cdk/releases).