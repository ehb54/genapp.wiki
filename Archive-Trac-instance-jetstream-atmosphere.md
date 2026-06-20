# Instance Jetstream Atmosphere

> Legacy Trac archive page imported from `instance_jetstream_atmosphere`. Source: [https://genapp.rocks/wiki/wiki/instance_jetstream_atmosphere](https://genapp.rocks/wiki/wiki/instance_jetstream_atmosphere). Review age, links, and examples before treating as current.

# Jetstream Atmosphere Instructions
 
A prepared instance for GenApp is available for [Jetstream](https://jetstream-cloud.org/Jetstream)'s [Atmosphere](https://use.jetstream-cloud.org/application/images)

## Prerequisites
To utilize this, you must have an active [XSEDE](https://www.xsede.org) allocation on Jetstream.  [Getting Started with XSEDE](https://www.xsede.org/web/site/for-users/getting-started). 

If you are unfamiliar with Jetstream's Atmosphere, you will likely need to gain familiarity with how to launch and connect to an instance. 
- [Here is a nice intro on getting started on Jetstream](https://jetstream-cloud.org/support/index.php).

In particular, you will need to add your public ssh key to [User->settings->Advanced->SSH Configuration](Archive-Trac-atmosphere-settings)

## Atmosphere Image

- GenApp Ubuntu 16_04 Dev Docker (current version 1.0-alpha)
![genapp-atmosphere.png](https://genapp.rocks/wiki/raw-attachment/wiki/instance_jetstream_atmosphere/genapp-atmosphere.png)
## Setting up
 1. Login with your credentials
  - {{{ssh xsede-username@ip-address-from-atmosphere-instance}}}
    - where *xsede-username* is replaced by your XSEDE user name
    - and *ip-address-from-atmosphere-instance* is the ip address for this instance reported from Atmosphere after the instance has gone "Active"
 1. Update the operating system
  - {{{sudo apt-get update && sudo apt-get dist-upgrade}}}
  - if instructed, reboot the system and go back to step 1.
 1. Add your user to the "genapp" group 
  - $ {{{sudo usermod -a -G genapp xsede-username}}}
    - where *xsede-username* is replaced by your XSEDE user name
 1. Logout and login again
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
