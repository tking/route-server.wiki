Mapping the requirements to current implementations. With current implementations released software versions for a particular implementation are meant. Available patches that are not part of a released software version are explicitly excluded from this mapping.

### "Must Haves" Requirements
| Requirement  | Bird          | Quagga | OpenBGPd | GoBGP |
| ------------- |:-------------:|:------:|:--------:|:-----:|
| Scalability to 1500 peers | ? | No  | No | ? |
| Per Peer RIBs | Yes | Yes  | Yes | Yes |
| Fast BGP convergence times | Yes | ?  | Yes | ? |
| Scalability of filters | Yes | ?  | Yes | ? |
| Fast reload of filters | Yes | ?  | Yes | ? |
| Decent memory requirements | Yes | ?  | ? | ? |
| Multi-Core support | No | No | No | Yes |
| Ipv4/IPv6 support | Yes | Yes | Yes | Yes |
| (Extended) BGP communities | Yes | Yes | Yes | Yes |
| Multi protocol support | Yes | Yes | Yes | Yes |
| Configuration | Yes | ? | Yes | Yes |
| GTSM | Yes | ? | Yes | No |

### "Nice to Have" Requirements
| Requirement  | Bird          | Quagga | OpenBGPd | GoBGP |
| ------------- |:-------------:|:------:|:--------:|:-----:|
| Route Flap Dampening | ? | ? | No | No |
| BFD | Broken | ? | No | No |
| RPKI Validation | Yes | ? | No | Yes |
| BGPSec Validation | No | No | No | No |
| Multi Path | Yes | ? | No | No |

### "Optional" Requirements
| Requirement  | Bird          | Quagga | OpenBGPd | GoBGP |
| ------------- |:-------------:|:------:|:--------:|:-----:|
| TCP MD5 passwords | Yes | Yes | Yes | Yes |
| Graceful restart | Yes | ? | Yes | No |
| FlowSpec | No | No | No | Yes |
| NetConf | No | No | No | No |
| NetConf over SSH | No | No | No | No |
| MRT dumps | Yes | Yes | Yes | Yes |
| Route refresh | Yes | ? | Yes | Yes |
| SNMP | No | No | No | No |
| BMP | No | No | No | Yes |