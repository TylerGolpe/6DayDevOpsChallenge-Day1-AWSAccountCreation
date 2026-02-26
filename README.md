<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Set Up An AWS Account

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-account-setup)

**Author:** Tyler Golpe  
**Email:** tylerogolpe@gmail.com

---

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-account-setup_r6s1t7u3)

---

## Introducing Today's Project!

This project is the beginning of the 6 days of DevOps track that I'm doing to show off the knowledge I've accumulated since starting my education at WGU. This first step is simply to create an AWS account. I already have an AWS account, secured with MFA, but I will be configuring the root account for monitoring (costs, billing) and creating a specific IAM user in IAM Identity Center with only the permissions necessary for the length of this project. I will be logging in to this IAM user for every part of this project after it's creation.

### Key tools and concepts

There weren't many key tools or concepts utilized in this portion of the project, but it does verify that a good starting line has been created to ensure a smooth continuation.

### Challenges and wins

This part of the project took roughly 10 minutes, maybe with a fresh account it would have taken 15-20 depending on how accurate my typing would have been.

---

## Creating My AWS Account

I've created an AWS account previously, but normally, this involves a full sign up process of a root user account. 

### Understanding the root user

The root user has access to all AWS resources, and is typically considered unsafe to be performing work within due to the power it has. Due to this, using a strong password to prevent any brute force attacks, and enabling MFA, is necessary.

---

## Setting Up Billing and Payment

I've gone ahead and selected the free account plan, provided contact information, and added a payment method. Ideally, this payment method will never see a charge from AWS, as we plan to utilize the free tier as much as possible.

### Why AWS requires a payment method

Since you can utilize more than the resources allocated to the free tier, a payment method is necessary to charge for anything extra that is utilized. 

---

## Completing Account Activation

This is the validation of the account, and setting it up to be fully activated.

### Identity verification and support plan

I verified my identity via SMS verification.
The Basic support plan includes 24/7 access to customer service, documentation, whitepapers, and AWS re:Post, the AWS version of StackOverflow that also includes articles for new, complex, or unique solutions and architectures.

---

## Enabling Free Tier Alerts

In this step, I'm ensuring that the PDF invoices will be sent to my email, and also ensuring that I will get AWS free tier usage alerts.

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-account-setup_j6k1l7m3)

### Why usage alerts matter

Usage alerts will ensure that we don't go over any free-tier limites and incur any unwanted charges.

---

## Securing the Account with MFA

I enabled MFA for the root user account in IAM using a passkey instead of the typical one-time password. The passkey is generally a better option, as it encompasses the "something you have" option of MFA (which is combined with the "something you know" option of a password). Typically, however, an authenticator app will generate a random passcode every 30 seconds, typically 6 digits long, and can be likened to any verification codes that are typically sent via email or text.

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-account-setup_e3f7g2h8)

---

---
