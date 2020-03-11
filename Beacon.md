# Beacon infrastructure

The Beacon is one of the easy-peasy feature of HyperBorg. Its role is to keep informed about other HypberBorg modules on the local network. This way, no module needs to be preconfigured. They are discovered and added to the mesh.

## Beacon working overview

When a HyperBorg modules is started up on any device connected to the local lan, it pings a broadcast message around to see if there is another, already existing mesh. If so, it creates the necesseary handshakes and joins to their group.
