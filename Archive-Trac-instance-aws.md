# Instance Aws

> Legacy Trac archive page imported from `instance_aws`. Source: [https://genapp.rocks/wiki/wiki/instance_aws](https://genapp.rocks/wiki/wiki/instance_aws). Review age, links, and examples before treating as current.

# Amazon Web Services AWS Instructions
 
A prepared instance for GenApp is available for AWS and should be available in the Community AMI's.

## Prerequisites
You should be familiar with launching and accessing VM instances launched from the [AWS EC2 console](https://console.aws.amazon.com/ec2).  

For more background information, see [Getting started with EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html).

Notes:

This image runs ok on a t2.micro "Free tier" type (of course, if you are going to have heavy usage or your underlying computational modules have special needs, please choose an appropriate type) ![genapp-aws-instance-type.png](https://genapp.rocks/wiki/raw-attachment/wiki/instance_aws/genapp-aws-instance-type.png)

When setting up security groups, make sure you enable http. ![genapp-aws-secgroup.png](https://genapp.rocks/wiki/raw-attachment/wiki/instance_aws/genapp-aws-secgroup.png)

## AWS AMI

- **Note: this AMI is available ONLY using the US West (Oregon) region**
- GenApp 1.0 Alpha Ubuntu 16
  ![genapp-aws.png](https://genapp.rocks/wiki/raw-attachment/wiki/instance_aws/genapp-aws.png)
## Setting up
 1. Login with your credentials
  - {{{ssh -i yourawskey.pem  ubuntu@ip-address-from-instance}}}
 1. Update the operating system
  - {{{sudo apt-get update && sudo apt-get dist-upgrade}}}
  - if instructed, reboot the system and go back to step 1.
 1. update to the latest version of GenApp
  - $ {{{svn update /src/genapp}}}
 1. Set the configuration for your instance
  - $ {{{$GENAPP/sbin/setconfig.pl -f -pj}}}
    - The created {{{$GENAPP/etc/config.json}}} can also be manually edited
    - $ {{{$GENAPP/sbin/setconfig -h}}} will list options available for advanced usage
 1. Reconfigure your system 
  - $ {{{$GENAPP/sbin/reconfig}}}
- The VM instance should now be ready to use. 
- You should next [follow post install steps outlined here](Install-GenApp#afterinstall).
  - note that the postfix mail server is already setup and running, but you will need to add proper values to each application's appconfig.json manually if you wish to use the "admin" and "feedback" systems.
  - e.g. add or edit this block in appconfig.json, replacing the key values appropriately:
```
    "mail"     : {
	"admin"    : "<redacted-email>"
	,"feedback" : "<redacted-email>"
	,"from"     : "the.host.name"
    }
```
  - in a future update, we will work to simplify the email setup
## Security
- [Secure your public facing website!](Deployment-HTTPS)
