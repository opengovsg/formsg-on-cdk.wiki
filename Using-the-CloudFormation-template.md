This step-by-step guide will take the reader through setting up Form on an AWS account, ready for demonstration.

# Prerequisites
- An AWS account
- An [account](./Signing-up-for-email) with an SMTP service, such as MailerSend, or your government email servers

# Caveats
This template will create resources that either fall outside the AWS Free Tier, or will cause spending beyond the Free Tier.
Please ensure that you are able and authorized to pay for the spending incurred on AWS before proceeding to deploy.

In particular, the template will create:

- Dependencies on Fargate
- A DocumentDB cluster that uses two t3-medium instances (AWS Free Tier only provides enough compute hours per month for one)

Depending on usage patterns, you may also have to pay for network transfer data between your Form deployment and your users.

# Setting Up on AWS
- Login to the AWS console. From there, navigate to CloudFormation by using the search bar
![cf-1](https://github.com/user-attachments/assets/9560cbdf-8637-4a70-8ea2-1c74292151d3)

- Create a new stack. Either:
  - Click `Create stack` when prompted, or
  - Choose `Stacks` from the sidebar, find the `Create stack` button on the right, then `With new resources (standard)`
![cf-2](https://github.com/user-attachments/assets/aed8258d-ebc8-4a3c-a8b6-f523acde5384)

- Select `Choose an existing template`, and select `Amazon S3 URL` as your template source.  
![cf-3](https://github.com/user-attachments/assets/71223cf6-3c62-4f5d-b087-782eb1383fc9)


  Specify `https://formsg-on-cdk.s3.ap-southeast-1.amazonaws.com/index.yml` as the url.



- Click `Next`.
- Scroll down, then enter the following details:
  - The server, username and password used for your SMTP service, to send emails, and
    an email address that the service will allow you to use to send emails from the application
![cf-4](https://github.com/user-attachments/assets/b2590396-df38-4fe7-aab5-51148e2d9d58)

  - The full and short names of the first agency to use the application, as well as its email domain
    (that is, the part of the email address after `@`)
![cf-5](https://github.com/user-attachments/assets/40c9d524-c720-4c2c-8cff-ba2038a9d737)

- Click `Next`.
- Scroll down, and select `Delete all newly created resources`. This is needed so that in the event of a failed deployment,
  everything will be neatly removed, so that you can attempt the deployment again.
![cf-6](https://github.com/user-attachments/assets/6d058e6f-9b20-483c-ad9f-9aea3b6505eb)

- Check `I acknowledge that AWS CloudFormation might create IAM resources`.
![cf-7](https://github.com/user-attachments/assets/bcc69c37-d3b5-4a46-8526-105d7cb0f0d0)

- Click `Next`.

- Wait ten to fifteen minutes as CloudFormation creates your stack. You may track progress by
  observing the events that appear as time passes.
    - You may wish to select the `Resources` tab to inspect what is being created as part of the process.
![cf-8](https://github.com/user-attachments/assets/56d79496-7599-4a7d-abe6-bf202a456455)

- When the creation is complete, navigate to `Outputs` to retrieve the URL where your newly deployed application can be found.
![cf-9](https://github.com/user-attachments/assets/0940afaa-3e1a-479b-827e-4a1c911a95b1)

- Opening the URL will take you to the landing page.
![cf-10](https://github.com/user-attachments/assets/4d009fab-ae7d-4e63-8d69-003ee355dc2d)

- Click `Log in`, then log in using an email address belonging to the domain you specified earlier.
- Wait for the one-time password to be delivered to the address mailbox, and enter it to log in.
- You will then be taken to the admin dashboard.
![cf-11](https://github.com/user-attachments/assets/816158ef-e34c-4be2-9ef5-bce1478d60ae)

# Next Steps
- In order for this to be considered ready for public access, we will have to add a trustworthy and easy-to-remember domain name. This is covered in another guide.