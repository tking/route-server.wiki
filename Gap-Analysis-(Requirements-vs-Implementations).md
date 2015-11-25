Mapping the requirements to current implementations. With current implementations released software versions for a particular implementation are meant. Available patches that are not part of a released software version are explicitly excluded from this mapping.

### "Must Haves" Requirements
| Requirements  | Bird          | Quagga | OpenBGPd | GoBGP |
| ------------- |:-------------:|:------:|:--------:|:-----:|
| Scalability to 1500 peers | ? | No  | No | ? |
| Per Peer RIBs | Yes | Yes  | Yes | Yes |
| Fast BGP conversion times | Yes | ?  | ? | ? |
| Scalability of filters | Yes | ?  | Yes | ? |
| Fast reload of filters | Yes | ?  | Yes | ? |
| Decent memory requirements | Yes | ?  | ? | ? |
| Multi-Core support | No | No | No | Yes |
| Ipv4/IPv6 support | Yes | Yes | Yes | Yes |
| (Extended) BGP communities | Yes | Yes | ? | ? |
| Multi protocol support | Yes | Yes | ? | ? |
| Configuration | Yes | ? | ? | ? |
| GTSM | Yes | ? | ? | ? |

### "Nice to Have" Requirements
| Requirements  | Bird          | Quagga | OpenBGPd | GoBGP |
| ------------- |:-------------:|:------:|:--------:|:-----:|
| Route Flap Dampening | ? | ? | ? | ? |
| BFD | Broken | ? | ? | ? |
| RPKI Validation | Yes | ? | ? | Yes |
| BGPSec Validation | No | No | No | No |
| Multi Path | Yes | ? | ? | Yes |

### "Optional" Requirements
| Requirements  | Bird          | Quagga | OpenBGPd | GoBGP |
| ------------- |:-------------:|:------:|:--------:|:-----:|
| TCP MD5 passwords | Yes | Yes | ? | ? |
| Graceful restart | Yes | ? | ? | ? |
| FlowSpec | No | No | ? | Yes |
| NetConf | No | No | ? | ? |
| NetConf over SSH | No | No | ? | ? |
| MRT dumps | Yes | Yes | ? | Yes |
| Route refresh | Yes | ? | ? | ? |
| SNMP | No | No | No | No |
| BMP | No | No | No | Yes |
