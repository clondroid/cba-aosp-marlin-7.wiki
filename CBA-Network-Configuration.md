
The CBA network architecture is depicted as the image below, the containers rely on the host's NAT and bridge device to connect to the network. The wireless features have been disabled in containers, the containers uses wireline "eth0" for the network connection.     

<img src="https://i.imgur.com/BdcJIlE.png" width="56%" height="56%" />

## References

- [LXC SimpleBridge](https://wiki.debian.org/LXC/SimpleBridge)
- [LXC MasqueradedBridge](https://wiki.debian.org/LXC/MasqueradedBridge)