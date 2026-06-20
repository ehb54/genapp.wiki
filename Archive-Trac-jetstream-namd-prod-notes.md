# Jetstream Namd Prod Notes

> Legacy Trac archive page imported from `jetstream_namd_prod_notes`. Source: [https://genapp.rocks/wiki/wiki/jetstream_namd_prod_notes](https://genapp.rocks/wiki/wiki/jetstream_namd_prod_notes). Review age, links, and examples before treating as current.

# namdrunner production notes
- from mike lowe [nova scheduler hints](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux_OpenStack_Platform/5/html/Configuration_Reference_Guide/section_compute-scheduler.html)
- from george turner
  - http://mypage.iu.edu/~turnerg/plot-instances.png
  - http://mypage.iu.edu/~turnerg/plot-instances-month.png
  - http://mypage.iu.edu/~turnerg/plot-instances-all.png

- mike lowe, mike packard
```
 created genapp-net as a shared network. Off the top of my head I don’t know if I also need to create the subnet as admin or if you can self service.

For those playing at home:
neutron net-create --shared --tenant-id 42b4f937e6aa41e79ba04d2a3a16fe13 genapp-net
```
