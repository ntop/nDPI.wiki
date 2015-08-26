<p align="center">
<img src="http://www.ntop.org/wp-content/uploads/2015/05/ntop.png" alt="NTOP">
</p>

#nDPI

####Open and Extensible LGPLv3 Deep Packet Inspection Library.

**nDPI** is an ntop-maintained superset of the popular _OpenDPI_ library. Released under the LGPL license, its goal is to extend the original library by adding new protocols that are otherwise available only on the paid version of OpenDPI. In addition to Unix platforms, we also support Windows, in order to provide you a cross-platform DPI experience. Furthermore, we have modified nDPI do be more suitable for traffic monitoring applications, by disabling specific features that slow down the DPI engine while being them un-necessary for network traffic monitoring.

**nDPI** is used by both [ntopng](http://www.ntop.org/products/traffic-analysis/ntop/) and [nProbe](http://www.ntop.org/products/netflow/nprobe/) for adding application-layer detection of protocols, regardless of the port being used. This means that it is possible to both detect known protocols on non-standard ports (e.g. detect http non ports other than 80), and also the opposite (e.g. detect Skype traffic on port 80). This is because nowadays the concept of port=application no longer holds.


#### Supported Protocols 

For a complete and up-to-date list of supported protocols always check out the [source code](https://github.com/ntop/nDPI/tree/dev/src/lib/protocols).

We are continuously extending nDPI and so far many protocols are supported including:

- FTP
- POP
- SMTP
- IMAP
- DNS
- IPP
- HTTP
- MDNS
- NTP
- NETBIOS
- NFS
- SSDP
- BGP
- SNMP
- XDMCP
- SMB
- SYSLOG
- DHCP
- PostgreSQL
- MySQL
- TDS
- DirectDownloadLink
- I23V5
- AppleJuice
- DirectConnect
- Socrates
- WinMX
- VMware
- PANDO
- Filetopia
- iMESH
- Kontiki
- OpenFT
- Kazaa/Fasttrack
- Gnutella
- eDonkey
- Bittorrent
- OFF
- AVI
- Flash
- OGG
- MPEG
- QuickTime
- RealMedia
- Windowsmedia
- MMS
- XBOX
- QQ
- MOVE
- RTSP
- Feidian
- Icecast
- PPLive
- PPStream
- Zattoo
- SHOUTCast
- SopCast
- TVAnts
- TVUplayer
- VeohTV
- QQLive
- Thunder/Webthunder
- Soulseek
- GaduGadu
- IRC
- Popo
- Jabber
- MSN
- Oscar
- Yahoo
- Battlefield
- Quake
- VRRP
- Steam
- Halflife2
- World of Warcraft
- Telnet
- STUN
- IPSEC
- GRE
- ICMP
- IGMP
- EGP
- SCTP
- OSPF
- IP in IP
- RTP
- RDP
- VNC
- PCAnywhere
- SSL
- SSH
- USENET
- MGCP
- IAX
- TFTP
- AFP
- StealthNet
- Aimini
- SIP
- Truphone
- ICMPv6
- DHCPv6
- Armagetron
- CrossFire
- Dofus
- Fiesta
- Florensia
- Guildwars
- HTTP Application Activesync
- Kerberos
- LDAP
- MapleStory
- msSQL
- PPTP
- WARCRAFT3
- World of Kung Fu
- MEEBO
- FaceBook
- Twitter
- DropBox
- Gmail
- Google Maps
- YouTube
- Skype
- Google
- DCE RPC
- NetFlow_IPFIX
- sFlow
- HTTP Connect (SSL over HTTP)
- HTTP Proxy
- Netflix
- Citrix
- CitrixOnline/GotoMeeting
- Apple (iMessage, FaceTime…)
- Webex
- WhatsApp
- Apple iCloud
- Viber
- Apple iTunes
- Radius
- WindowsUpdate
- TeamViewer
- Tuenti
- LotusNotes
- SAP
- GTP
- UPnP
- LLMNR
- RemoteScan
- Spotify
- H323
- OpenVPN
- NOE
- CiscoVPN
- TeamSpeak
- Tor
- CiscoSkinny
- RTCP
- RSYNC
- Oracle
- Corba
- UbuntuONE
- CNN
- Wikipedia
- Whois-DAS
- Collectd
- Redis
- ZeroMQ
- Megaco
- QUIC
- WhatsApp Voice
- Stracraft
- Teredo
- Snapchat
- Simet
- OpenSignal
- 99Taxi
- GloboTV
- Deezer
- Instagram
- Microsoft cloud services
- Twitch
- KakaoTalk Voice and Chat
- HotspotShield VPN

### Handling Encrypted Content

The trend of Internet traffic is going towards encrypted content often using SSL. In order to let nDPI support encrypted connections, we have added a decoder for SSL (both client and server) certificates, thus we can figure out the protocol using the encryption certificate. This allows us to identify protocols such as Citrix Online and Apple iCloud that otherwise would be undetected.

### Documentation

You can refer to NTOP [documentation](http://www.ntop.org/support/documentation/documentation/) pages for nDPI manuals.

## Please Contribute!

DPI is a time-consuming activity as protocols (in particular P2P) change quite often. This means that it’s necessary to update the code from time to time and add extensions. We would encourage anyone out there to help us adding or enhancing new protocols: we will put your contributions on our SVN and make them available to everyone free of charge. In fact the main reason why we decided to go for nDPI instead of using the original library, is that the company behind OpenDPI has never replied to our offers to merge the extensions we coded onto the original source code.