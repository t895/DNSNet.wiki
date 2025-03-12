Here are a few answers to the most commonly asked questions I get about the app!

## DNSNet isn't blocking content in this app! Why isn't it working?

DNSNet filters internet traffic based on DNS requests.

> 🗒️ **Info:** DNS stands for Domain Name System which acts as the translation between a hostname (google.com) and an IP address (172.217.194.139)

Most applications and websites will request for the main content of their service separately from any ads that they display. This allows DNSNet to very simply block and allow content based on a list of unwanted hostnames.

However, if an application is to load both the main content of their service and anything unwanted, **there is no way to block it using DNSNet or any other DNS-based content blocker** (e.g. PiHole, Rethink, AdGuard, AdAway, etc). There is no way to know if a service uses this method beforehand unless you test it. Even then, they can start using it at any time.

> ❗ **Note:** YouTube is known to do this. If you open an issue about YouTube, it will be closed and you will be referred here.

If you find a service that DNSNet is not effectively filtering while other similar apps can, [please report an issue](https://github.com/t895/DNSNet/issues/new) and I'll work on a fix.