Welcome to the route-server wiki!

Requirements from IXPs to route-servers:
* Scalability to 1500 peers: Large IXPs (e.g., AMS-IX, DE-CIX) already have around 1000 peers growing.
* Per Peer RIPs
* Fast BGP conversion times (within milliseconds)
* Scalability on filters: IP Prefix (100000), BGP Neighbours (1500), AS-Path (1500), BGP communities
* Fast reload of filters: Within 10 seconds
* Decent memory requirements (less than 32GB)
* Multii-Core support
* IPv4 / IPv6 support
* BGP communities / Extended BGP communities
* Multi protocol support: IPv4/IPv6 support (https://tools.ietf.org/html/rfc4760)
* Multi path: Add path (https://tools.ietf.org/html/draft-ietf-idr-add-paths-10)
* Graceful restart (https://tools.ietf.org/html/rfc4724)
* Route refresh (https://tools.ietf.org/html/rfc7313)
* RPKI (https://tools.ietf.org/html/rfc6810) / BGPSec (https://tools.ietf.org/html/draft-ietf-sidr-bgpsec-protocol-13) Validation 
* BFD (https://tools.ietf.org/html/rfc5880)
