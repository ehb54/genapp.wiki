# Vmimages

> Legacy Trac archive page imported from `vmimages`. Source: [https://genapp.rocks/wiki/wiki/vmimages](https://genapp.rocks/wiki/wiki/vmimages). Review age, links, and examples before treating as current.

# VM images

- html5/php 
  - slackgenapp20150528.img
  - ip, gateway in /usr/local/bin/etherup
  - slackware 14.1 64 bit
  - upgrades as of 2015-05-28
```
$ qemu-img info slackgenapp20150528.img
image: slackgenapp20150528.img
file format: qcow2
virtual size: 25G (26843545600 bytes)
disk size: 20G
cluster_size: 65536
```
  - system is setup to only allow /etc/ssh/sshd_config: AllowUsers ... users to ssh, so if you add a user & you want them to be able to ssh, add it here also.
