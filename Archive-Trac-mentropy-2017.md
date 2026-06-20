# Mentropy 2017

> Legacy Trac archive page imported from `mentropy_2017`. Source: [https://genapp.rocks/wiki/wiki/mentropy_2017](https://genapp.rocks/wiki/wiki/mentropy_2017). Review age, links, and examples before treating as current.

# mobile entropy 2017 uk setup
- centos 6.8 (final)
- on boot {{{ $ sg genapp "/etc/init.d/rc.genapp start" }}}
- dhcpd running on eth1
  - gateway (mentropy) 192.168.154.1
  - leases 192.168.154.50 thru .254

## older notes
- ifconfig -a
```
eth0      Link encap:Ethernet  HWaddr 00:25:90:5D:38:24  
          inet6 addr: fe80::225:90ff:fe5d:3824/64 Scope:Link
          UP BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:4 errors:0 dropped:0 overruns:0 frame:0
          TX packets:202 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:618 (618.0 b)  TX bytes:8700 (8.4 KiB)
          Memory:dde60000-dde7ffff 

eth1      Link encap:Ethernet  HWaddr 00:25:90:5D:38:25  
          inet6 addr: fe80::225:90ff:fe5d:3825/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:30 errors:0 dropped:0 overruns:0 frame:0
          TX packets:36 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:5010 (4.8 KiB)  TX bytes:10728 (10.4 KiB)
          Memory:ddee0000-ddefffff 

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:20327 errors:0 dropped:0 overruns:0 frame:0
          TX packets:20327 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:4773539 (4.5 MiB)  TX bytes:4773539 (4.5 MiB)

virbr0    Link encap:Ethernet  HWaddr 52:54:00:FE:47:68  
          inet addr:192.168.122.1  Bcast:192.168.122.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:0 (0.0 b)  TX bytes:0 (0.0 b)

virbr0-nic Link encap:Ethernet  HWaddr 52:54:00:FE:47:68  
          BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:500 
          RX bytes:0 (0.0 b)  TX bytes:0 (0.0 b)

wlan0     Link encap:Ethernet  HWaddr 00:21:2F:50:5B:EF  
          inet addr:130.246.235.59  Bcast:130.246.235.255  Mask:255.255.255.0
          inet6 addr: fe80::221:2fff:fe50:5bef/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:1843741 errors:0 dropped:0 overruns:0 frame:0
          TX packets:179150 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:176239572 (168.0 MiB)  TX bytes:31622201 (30.1 MiB)
```

- eth1 connected to switch
- clean windows 10 installs, 1 ethernet port, dhclient running
```

```
