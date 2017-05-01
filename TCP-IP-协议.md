OSI 七层(四层) 模型（对于application ,presentation, session 三层的区别我分不清， 看 Eli the computer guy 的视频）

- Application(应用层)
> - http, smtp, pop3, ssh, ftp, sftp, telnet, SNMP 等等属于 Application 层
- Presentation(显示层)
> - TIFF,GIF,JPEG,PICT,ASCII,EBCDIC,encryption,MPEG,MIDI,HTML
- Session(会话层)
> - RPC,SQL,NFS
- transport(传输层)
> - tcp, udp 协议属于这一层。 tcp 协议有 windowing 操作，会把数据分成 packets, 然后把 packets 发送出去，收到 ack 之后，会接着发送 packets 直到发送完所有 packets 位置。udp 不关心 ack, 所以发送速度一般比 tcp 快。tcp 设计是考虑到网络连接可能不好；而 udp 认为网络连接很好。
- internet(网络层)
> - IP, DNS, HDCP, NAT, Route, ICMP(ping) 等与域名 IP 相关的协议属于这一层， 子网划分属于网络层的问题
> - ARP(Address Resolution Protocol) 根据 IP 地址获取 Mac 的协议。ARP 给出的 Mac 可以伪造，称为 ARP欺骗
- data link(连接层)

- physical（物理层）
> - 硬件设备(比如 switch, hub 等)有没有连接好的问题，属于这一层





smbshare(?)

