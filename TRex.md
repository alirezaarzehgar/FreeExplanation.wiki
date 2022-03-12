# TRex Document

# Install TRex
```
VERSION=2.93
URL="https://trex-tgn.cisco.com/trex/release/v${VERSION}.tar.gz"

wget ${URL} --no-check-certificate --no-clobber
tar xf $(basename ${URL})
cd $(basename ${URL})
```

# install TRex client
```
VERSION=2.93
URL="https://trex-tgn.cisco.com/trex/release/v${VERSION}.tar.gz"

wget ${URL} --no-check-certificate --no-clobber
tar xf $(basename ${URL})
tar xf v${VERSION}/trex_client_v${VERSION}.tar.gz
cd trex_client
```

# sample configs
```
# TRex Server
# /etc/trex_cfg.yaml
- version: 2
  interfaces: ['03:00.0', '03:00.1']
  port_info:
      - ip: 10.0.1.1
        default_gw: 10.0.1.2
      - ip: 10.0.2.1
        default_gw: 10.0.2.2
```

```
#Device Under Test
#FreeBSD
ifconfig igb0 up
ifconfig igb1 up
ifconfig igb0 10.0.1.2/24
ifconfig igb1 10.0.2.2/24
route add -net 48.0.0.0/8 10.0.1.1
route add -net 16.0.0.0/8 10.0.2.1
arp -s 10.0.1.1 00:0b:ab:f1:fe:44
arp -s 10.0.2.1 00:0b:ab:f1:fe:45

#LINUX
echo 1 > /proc/sys/net/ipv4/ip_forward
ifconfig enp3s0f0 up
ifconfig enp3s0f0 up
ifconfig enp3s0f0 10.0.1.2/24
ifconfig enp3s0f1 10.0.2.2/24
ip route add 48.0.0.0/8 via 10.0.1.1
ip route add 16.0.0.0/8 via 10.0.2.1
```