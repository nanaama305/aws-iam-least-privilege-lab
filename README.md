# 🔐 AWS IAM Least Privilege Lab

##  Overview

This project demonstrates how to implement the **Principle of Least Privilege** using IAM in AWS.

I simulated a real-world environment by creating different user roles and controlling their access based on responsibilities.


##  Objectives

* Understand risks of over-permissioned users
* Apply least privilege access control
* Implement basic IAM security best practices

##  Architecture

* 3 IAM Users:

  * Admin User
  * Developer User
  * Auditor User
* Custom IAM Policy for restricted access
* MFA enabled for additional security



##  Problem

Initially, the Developer user was granted **AdministratorAccess**, which allowed full control over AWS resources.

This created a major security risk:

* Unauthorized access to sensitive resources
* Ability to modify or delete infrastructure
* Increased attack surface


##  Experiment

I tested the over-permissioned setup by logging in as the Developer user and confirming access to:

* IAM
* Other AWS services outside their role


##  Solution

I removed the excessive permissions and implemented a **custom IAM policy** with limited S3 access.



##  Security Improvements

* Enforced **Least Privilege Principle**
* Restricted Developer access to only required services
* Assigned ReadOnlyAccess to Auditor
* Enabled **Multi-Factor Authentication (MFA)** for Admin user


## User Roles

### Admin User

* Full access to AWS resources
* MFA enabled

### Developer User

* Limited to S3 operations only
* No access to IAM or other services

###  Auditor User

* Read-only access across AWS
* Cannot modify any resources



##  Mistake & Fix

### Mistake:

Developer user was granted full administrative access.

### Fix:

Replaced with a custom least-privilege policy scoped to S3.


## Key Learnings

* Over-permissioning is a major security risk
* Least privilege reduces attack surface
* IAM policies must be carefully scoped
* MFA adds an extra layer of protection



## Future Improvements

* Restrict S3 access to specific buckets
* Implement IAM roles instead of users
* Add logging and monitoring (CloudTrail)


## Conclusion

This project demonstrates practical IAM security implementation and highlights the importance of controlling access in cloud environments.\

<img width="672" height="517" alt="IAM-Least-Privilege-Architecture drawio" src="https://github.com/user-attachments/assets/4e23906c-a528-4fdb-a973-cb209d000e8c" />

