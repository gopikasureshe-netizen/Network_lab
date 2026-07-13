mtech@programming-lab-13:~$ ifconfig
enp2s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.10.1.88  netmask 255.255.0.0  broadcast 10.10.255.255
        inet6 fe80::bc1b:7610:74e9:bcfc  prefixlen 64  scopeid 0x20<link>
        ether f4:6b:8c:8d:10:93  txqueuelen 1000  (Ethernet)
        RX packets 812126  bytes 1163221294 (1.1 GB)
        RX errors 0  dropped 33  overruns 0  frame 0
        TX packets 195009  bytes 14604206 (14.6 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 1722  bytes 204994 (204.9 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 1722  bytes 204994 (204.9 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

mtech@programming-lab-13:~$ ip 
Usage: ip [ OPTIONS ] OBJECT { COMMAND | help }
       ip [ -force ] -batch filename
where  OBJECT := { address | addrlabel | fou | help | ila | ioam | l2tp | link |
                   macsec | maddress | monitor | mptcp | mroute | mrule |
                   neighbor | neighbour | netconf | netns | nexthop | ntable |
                   ntbl | route | rule | sr | tap | tcpmetrics |
                   token | tunnel | tuntap | vrf | xfrm }
       OPTIONS := { -V[ersion] | -s[tatistics] | -d[etails] | -r[esolve] |
                    -h[uman-readable] | -iec | -j[son] | -p[retty] |
                    -f[amily] { inet | inet6 | mpls | bridge | link } |
                    -4 | -6 | -M | -B | -0 |
                    -l[oops] { maximum-addr-flush-attempts } | -br[ief] |
                    -o[neline] | -t[imestamp] | -ts[hort] | -b[atch] [filename] |
                    -rc[vbuf] [size] | -n[etns] name | -N[umeric] | -a[ll] |
                    -c[olor]}
mtech@programming-lab-13:~$ sudo iftop -i enp2s0
interface: enp2s0
IP address is: 10.10.1.88
MAC address is: f4:6b:8c:8d:10:93
mtech@programming-lab-13:~/Desktop$ ping 10.10.1.71 -c 4
PING 10.10.1.71 (10.10.1.71) 56(84) bytes of data.
64 bytes from 10.10.1.71: icmp_seq=1 ttl=64 time=0.388 ms
64 bytes from 10.10.1.71: icmp_seq=2 ttl=64 time=0.571 ms
64 bytes from 10.10.1.71: icmp_seq=3 ttl=64 time=0.587 ms
64 bytes from 10.10.1.71: icmp_seq=4 ttl=64 time=0.646 ms

--- 10.10.1.71 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3077ms
rtt min/avg/max/mdev = 0.388/0.548/0.646/0.096 ms
mtech@programming-lab-13:~/Desktop$ traceroute  google.com
traceroute to google.com (142.250.77.110), 30 hops max, 60 byte packets
 1  _gateway (10.10.1.2)  0.750 ms  0.740 ms  0.736 ms
 2  * * *
 3  * * *
 4  * * *
 5  * * *
 6  * * *
 7  * * *
 8  * * *
 9  * * *
10  * * *
11  * * *
12  * * *
13  * * *
14  * * *
15  * * *
16  * * *
17  * * *
18  * * *
19  * * *
20  * * *
21  * * *
22  * * *
23  * * *
24  * * *
25  * * *
26  * * *
27  * * *
28  * * *
29  * * *
30  * * *
mtech@programming-lab-13:~/Desktop$ mtr google.com
mtech@programming-lab-13:~/Desktop$ nano lab1.md
mtech@programming-lab-13:~/Desktop$ man netstat
mtech@programming-lab-13:~/Desktop$ netstat -u
Active Internet connections (w/o servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State      
udp        0      0 programming-lab-:bootpc _gateway:bootps         ESTABLISHED
mtech@programming-lab-13:~/Desktop$ man netstat
mtech@programming-lab-13:~/Desktop$ man whois
mtech@programming-lab-13:~/Desktop$ whois google.com
   Domain Name: GOOGLE.COM
   Registry Domain ID: 2138514_DOMAIN_COM-VRSN
   Registrar WHOIS Server: whois.markmonitor.com
   Registrar URL: http://www.markmonitor.com
   Updated Date: 2019-09-09T15:39:04Z
   Creation Date: 1997-09-15T04:00:00Z
   Registry Expiry Date: 2028-09-14T04:00:00Z
   Registrar: MarkMonitor Inc.
   Registrar IANA ID: 292
   Registrar Abuse Contact Email: abusecomplaints@markmonitor.com
   Registrar Abuse Contact Phone: +1.2086851750
   Domain Status: clientDeleteProhibited https://icann.org/epp#clientDeleteProhibited
   Domain Status: clientTransferProhibited https://icann.org/epp#clientTransferProhibited
   Domain Status: clientUpdateProhibited https://icann.org/epp#clientUpdateProhibited
   Domain Status: serverDeleteProhibited https://icann.org/epp#serverDeleteProhibited
   Domain Status: serverTransferProhibited https://icann.org/epp#serverTransferProhibited
   Domain Status: serverUpdateProhibited https://icann.org/epp#serverUpdateProhibited
   Name Server: NS1.GOOGLE.COM
   Name Server: NS2.GOOGLE.COM
   Name Server: NS3.GOOGLE.COM
   Name Server: NS4.GOOGLE.COM
   DNSSEC: unsigned
   URL of the ICANN Whois Inaccuracy Complaint Form: https://www.icann.org/wicf/
>>> Last update of whois database: 2026-07-13T04:29:09Z <<<

For more information on Whois status codes, please visit https://icann.org/epp

NOTICE: The expiration date displayed in this record is the date the
registrar's sponsorship of the domain name registration in the registry is
currently set to expire. This date does not necessarily reflect the expiration
date of the domain name registrant's agreement with the sponsoring
registrar.  Users may consult the sponsoring registrar's Whois database to
view the registrar's reported date of expiration for this registration.

TERMS OF USE: You are not authorized to access or query our Whois
database through the use of electronic processes that are high-volume and
automated except as reasonably necessary to register domain names or
modify existing registrations; the Data in VeriSign Global Registry
Services' ("VeriSign") Whois database is provided by VeriSign for
information purposes only, and to assist persons in obtaining information
about or related to a domain name registration record. VeriSign does not
guarantee its accuracy. By submitting a Whois query, you agree to abide
by the following terms of use: You agree that you may use this Data only
for lawful purposes and that under no circumstances will you use this Data
to: (1) allow, enable, or otherwise support the transmission of mass
unsolicited, commercial advertising or solicitations via e-mail, telephone,
or facsimile; or (2) enable high volume, automated, electronic processes
that apply to VeriSign (or its computer systems). The compilation,
repackaging, dissemination or other use of this Data is expressly
prohibited without the prior written consent of VeriSign. You agree not to
use electronic processes that are automated and high-volume to access or
query the Whois database except as reasonably necessary to register
domain names or modify existing registrations. VeriSign reserves the right
to restrict your access to the Whois database in its sole discretion to ensure
operational stability.  VeriSign may restrict or terminate your access to the
Whois database for failure to abide by these terms of use. VeriSign
reserves the right to modify these terms at any time.

The Registry database contains ONLY .COM, .NET, .EDU domains and
Registrars.
Domain Name: google.com
Registry Domain ID: 2138514_DOMAIN_COM-VRSN
Registrar WHOIS Server: whois.markmonitor.com
Registrar URL: http://www.markmonitor.com
Updated Date: 2024-08-02T02:17:33+0000
Creation Date: 1997-09-15T07:00:00+0000
Registrar Registration Expiration Date: 2028-09-13T07:00:00+0000
Registrar: MarkMonitor, Inc.
Registrar IANA ID: 292
Registrar Abuse Contact: https://corp.markmonitor.com/domain/ui/abuse-report
Registrar Abuse Contact Phone: +1.2086851750
Domain Status: clientUpdateProhibited (https://www.icann.org/epp#clientUpdateProhibited)
Domain Status: clientTransferProhibited (https://www.icann.org/epp#clientTransferProhibited)
Domain Status: clientDeleteProhibited (https://www.icann.org/epp#clientDeleteProhibited)
Domain Status: serverUpdateProhibited (https://www.icann.org/epp#serverUpdateProhibited)
Domain Status: serverTransferProhibited (https://www.icann.org/epp#serverTransferProhibited)
Domain Status: serverDeleteProhibited (https://www.icann.org/epp#serverDeleteProhibited)
Registrant Organization: Google LLC
Registrant Country: US
Registrant Email: Select Request Email Form at https://domains.markmonitor.com/whois/google.com
Tech Email: Select Request Email Form at https://domains.markmonitor.com/whois/google.com
Name Server: ns3.google.com
Name Server: ns1.google.com
Name Server: ns2.google.com
Name Server: ns4.google.com
DNSSEC: unsigned
URL of the ICANN WHOIS Data Problem Reporting System: http://wdprs.internic.net/
>>> Last update of WHOIS database: 2026-07-13T04:26:37+0000 <<<

For more information on WHOIS status codes, please visit:
  https://www.icann.org/resources/pages/epp-status-codes

If you wish to contact this domain’s Registrant or Technical
contact, and such email address is not visible above, you may do so via our web
form, pursuant to ICANN’s Temporary Specification. To verify that you are not a
robot, please enter your email address to receive a link to a page that
facilitates email communication with the relevant contact(s).

Web-based WHOIS:
  https://domains.markmonitor.com/whois/contact/google.com

If you have a legitimate interest in viewing the non-public WHOIS details, send
your request and the reasons for your request to whoisrequest@markmonitor.com
and specify the domain name in the subject line. We will review that request and
may ask for supporting documentation and explanation.

The data in MarkMonitor’s WHOIS database is provided for information purposes,
and to assist persons in obtaining information about or related to a domain
name’s registration record. While MarkMonitor believes the data to be accurate,
the data is provided "as is" with no guarantee or warranties regarding its
accuracy.

By submitting a WHOIS query, you agree that you will use this data only for
lawful purposes and that, under no circumstances will you use this data to:
  (1) allow, enable, or otherwise support the transmission by email, telephone,
or facsimile of mass, unsolicited, commercial advertising, or spam; or
  (2) enable high volume, automated, or electronic processes that send queries,
data, or email to MarkMonitor (or its systems) or the domain name contacts (or
its systems).

MarkMonitor reserves the right to modify these terms at any time.

By submitting this query, you agree to abide by this policy.

MarkMonitor Domain Management(TM)
Protecting companies and consumers in a digital world.

Visit MarkMonitor at https://www.markmonitor.com
Contact us at +1.8007459229
In Europe, at +44.02032062220
--
mtech@programming-lab-13:~/Desktop$ nslookup google.com
Server:		127.0.0.53
Address:	127.0.0.53#53

Non-authoritative answer:
Name:	google.com
Address: 142.250.66.14
Name:	google.com
Address: 2404:6800:4007:83b::200e

mtech@programming-lab-13:~/Desktop$ sudo nmap -a 10.10.1.71
[sudo] password for mtech: 
nmap: option '-a' is ambiguous; possibilities: '-append-output' '-allports' '-adler32'
See the output of nmap -h for a summary of options.
mtech@programming-lab-13:~/Desktop$ sudo nmap -A 10.10.1.71
Starting Nmap 7.80 ( https://nmap.org ) at 2026-07-13 10:06 IST
Nmap scan report for 10.10.1.71
Host is up (0.00051s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8D:29:F4 (Unknown)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
OS:SCAN(V=7.80%E=4%D=7/13%OT=22%CT=1%CU=38044%PV=Y%DS=1%DC=D%G=Y%M=F46B8C%T
OS:M=6A546B3D%P=x86_64-pc-linux-gnu)SEQ(SP=104%GCD=1%ISR=10C%TI=Z%CI=Z%II=I
OS:%TS=A)OPS(O1=M5B4ST11NW7%O2=M5B4ST11NW7%O3=M5B4NNT11NW7%O4=M5B4ST11NW7%O
OS:5=M5B4ST11NW7%O6=M5B4ST11)WIN(W1=FE88%W2=FE88%W3=FE88%W4=FE88%W5=FE88%W6
OS:=FE88)ECN(R=Y%DF=Y%T=40%W=FAF0%O=M5B4NNSNW7%CC=Y%Q=)T1(R=Y%DF=Y%T=40%S=O
OS:%A=S+%F=AS%RD=0%Q=)T2(R=N)T3(R=N)T4(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=
OS:0%Q=)T5(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)T6(R=Y%DF=Y%T=40%W=0%
OS:S=A%A=Z%F=R%O=%RD=0%Q=)T7(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)U1(
OS:R=Y%DF=N%T=40%IPL=164%UN=0%RIPL=G%RID=G%RIPCK=G%RUCK=G%RUD=G)IE(R=Y%DFI=
OS:N%T=40%CD=S)

Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.51 ms 10.10.1.71

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 12.17 seconds
mtech@programming-lab-13:~/Desktop$ man nmap
mtech@programming-lab-13:~/Desktop$ nano lab1.md
mtech@programming-lab-13:~/Desktop$ nano lab1.md
mtech@programming-lab-13:~/Desktop$ tcpdump 
tcpdump: enp2s0: You don't have permission to capture on that device
(socket: Operation not permitted)
mtech@programming-lab-13:~/Desktop$ sudo tcpdump
[sudo] password for mtech: 
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on enp2s0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
10:23:10.359108 IP 10.10.1.54.42734 > 255.255.255.255.29810: UDP, length 366
10:23:10.377545 IP programming-lab-13.42491 > dns.google.domain: 58350+ [1au] PTR? 54.1.10.10.in-addr.arpa. (52)
10:23:10.419663 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:10.691787 IP dns.google.domain > programming-lab-13.42491: 58350 NXDomain 0/0/1 (52)
10:23:10.691902 IP programming-lab-13.42491 > dns.google.domain: 58350+ PTR? 54.1.10.10.in-addr.arpa. (41)
10:23:10.710699 IP dns.google.domain > programming-lab-13.42491: 58350 NXDomain 0/0/0 (41)
10:23:10.711194 IP programming-lab-13.50203 > dns.google.domain: 53256+ [1au] PTR? 88.1.10.10.in-addr.arpa. (52)
10:23:10.801719 IP dns.google.domain > programming-lab-13.50203: 53256 NXDomain 0/0/1 (52)
10:23:10.801834 IP programming-lab-13.50203 > dns.google.domain: 53256+ PTR? 88.1.10.10.in-addr.arpa. (41)
10:23:10.824012 IP dns.google.domain > programming-lab-13.50203: 53256 NXDomain 0/0/0 (41)
10:23:10.825126 IP programming-lab-13.43024 > dns.google.domain: 57176+ [1au] PTR? 5.1.10.10.in-addr.arpa. (51)
10:23:10.860185 IP dns.google.domain > programming-lab-13.43024: 57176 NXDomain 0/0/1 (51)
10:23:10.860298 IP programming-lab-13.43024 > dns.google.domain: 57176+ PTR? 5.1.10.10.in-addr.arpa. (40)
10:23:10.879329 IP dns.google.domain > programming-lab-13.43024: 57176 NXDomain 0/0/0 (40)
10:23:10.879714 IP programming-lab-13.50920 > dns.google.domain: 3823+ [1au] PTR? 2.1.10.10.in-addr.arpa. (51)
10:23:10.942081 IP dns.google.domain > programming-lab-13.50920: 3823 NXDomain 0/0/1 (51)
10:23:10.942201 IP programming-lab-13.50920 > dns.google.domain: 3823+ PTR? 2.1.10.10.in-addr.arpa. (40)
10:23:10.961137 IP dns.google.domain > programming-lab-13.50920: 3823 NXDomain 0/0/0 (40)
10:23:11.007455 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:11.082771 IP 10.10.1.55.34427 > 255.255.255.255.29810: UDP, length 366
10:23:11.104681 IP programming-lab-13.51974 > dns.google.domain: 49631+ [1au] PTR? 55.1.10.10.in-addr.arpa. (52)
10:23:11.426297 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:11.699743 ARP, Request who-has 10.10.1.70 tell _gateway, length 46
10:23:12.429697 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:13.007412 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:13.367071 IP 10.10.1.53.60634 > 255.255.255.255.29810: UDP, length 366
10:23:13.433061 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:16.206775 IP programming-lab-13.59728 > dns.google.domain: 27319+ [1au] PTR? 70.1.10.10.in-addr.arpa. (52)
10:23:16.267453 IP dns.google.domain > programming-lab-13.59728: 27319 NXDomain 0/0/1 (52)
10:23:16.267649 IP programming-lab-13.59728 > dns.google.domain: 27319+ PTR? 70.1.10.10.in-addr.arpa. (41)
10:23:16.288301 IP dns.google.domain > programming-lab-13.59728: 27319 NXDomain 0/0/0 (41)
10:23:16.288790 IP programming-lab-13.39635 > dns.google.domain: 19264+ [1au] PTR? 53.1.10.10.in-addr.arpa. (52)
10:23:16.364592 IP dns.google.domain > programming-lab-13.39635: 19264 NXDomain 0/0/1 (52)
10:23:16.364785 IP programming-lab-13.39635 > dns.google.domain: 19264+ PTR? 53.1.10.10.in-addr.arpa. (41)
10:23:16.381238 IP dns.google.domain > programming-lab-13.39635: 19264 NXDomain 0/0/0 (41)
10:23:16.446396 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:17.007454 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:17.466521 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:18.072233 ARP, Request who-has 10.10.1.119 tell 10.10.1.107, length 46
10:23:18.080724 IP programming-lab-13.49136 > dns.google.domain: 24651+ [1au] PTR? 119.1.10.10.in-addr.arpa. (53)
10:23:18.181475 IP dns.google.domain > programming-lab-13.49136: 24651 NXDomain 0/0/1 (53)
10:23:18.181675 IP programming-lab-13.49136 > dns.google.domain: 24651+ PTR? 119.1.10.10.in-addr.arpa. (42)
10:23:18.199733 IP dns.google.domain > programming-lab-13.49136: 24651 NXDomain 0/0/0 (42)
10:23:18.200190 IP programming-lab-13.35525 > dns.google.domain: 37965+ [1au] PTR? 107.1.10.10.in-addr.arpa. (53)
10:23:18.318963 IP dns.google.domain > programming-lab-13.35525: 37965 NXDomain 0/0/1 (53)
10:23:18.319167 IP programming-lab-13.35525 > dns.google.domain: 37965+ PTR? 107.1.10.10.in-addr.arpa. (42)
10:23:18.339925 IP dns.google.domain > programming-lab-13.35525: 37965 NXDomain 0/0/0 (42)
10:23:18.469844 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:19.007420 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:19.094621 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:23:19.120962 IP programming-lab-13.41841 > dns.google.domain: 3861+ [1au] PTR? 216.1.168.192.in-addr.arpa. (55)
10:23:19.227429 IP dns.google.domain > programming-lab-13.41841: 3861 NXDomain 0/0/1 (55)
10:23:19.227630 IP programming-lab-13.41841 > dns.google.domain: 3861+ PTR? 216.1.168.192.in-addr.arpa. (44)
10:23:19.246377 IP dns.google.domain > programming-lab-13.41841: 3861 NXDomain 0/0/0 (44)
10:23:19.473180 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:20.452820 IP 10.10.1.54.42734 > 255.255.255.255.29810: UDP, length 366
10:23:20.526549 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:20.793205 ARP, Request who-has 10.10.1.69 tell _gateway, length 46
10:23:20.888746 IP programming-lab-13.56927 > dns.google.domain: 43532+ [1au] PTR? 69.1.10.10.in-addr.arpa. (52)
10:23:20.931776 IP dns.google.domain > programming-lab-13.56927: 43532 NXDomain 0/0/1 (52)
10:23:20.931934 IP programming-lab-13.56927 > dns.google.domain: 43532+ PTR? 69.1.10.10.in-addr.arpa. (41)
10:23:20.946744 IP dns.google.domain > programming-lab-13.56927: 43532 NXDomain 0/0/0 (41)
10:23:21.007469 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:21.172737 IP 10.10.1.55.34427 > 255.255.255.255.29810: UDP, length 366
10:23:21.196601 ARP, Request who-has programming-lab-13 tell _gateway, length 46
10:23:21.196620 ARP, Reply programming-lab-13 is-at f4:6b:8c:8d:10:93 (oui Unknown), length 28
10:23:21.529932 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:22.533243 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:23.007505 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:23.457029 IP 10.10.1.53.60634 > 255.255.255.255.29810: UDP, length 366
10:23:23.543082 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:24.094582 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:23:24.546665 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:24.576903 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:24.603283 ARP, Request who-has 10.10.1.112 tell _gateway, length 46
10:23:24.632672 IP programming-lab-13.58034 > dns.google.domain: 49696+ [1au] PTR? 22.0.0.224.in-addr.arpa. (52)
10:23:24.637973 IP 10.10.1.52.56339 > 255.255.255.255.29810: UDP, length 366
10:23:24.961735 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:25.007656 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:25.550022 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:25.590222 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:25.968516 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:26.583370 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:27.007610 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:34.748003 IP programming-lab-13.39496 > dns.google.domain: 5246+ [1au] PTR? 52.1.10.10.in-addr.arpa. (52)
10:23:34.786527 IP dns.google.domain > programming-lab-13.39496: 5246 NXDomain 0/0/1 (52)
10:23:34.786723 IP programming-lab-13.39496 > dns.google.domain: 5246+ PTR? 52.1.10.10.in-addr.arpa. (41)
10:23:34.803211 IP dns.google.domain > programming-lab-13.39496: 5246 NXDomain 0/0/0 (41)
10:23:35.007769 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:35.593842 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:35.686653 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:35.968147 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:36.606488 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:36.690001 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:36.969333 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:37.007513 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:37.693544 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:38.703590 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:39.007727 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:39.094988 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:23:39.706930 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:40.672806 IP 10.10.1.54.42734 > 255.255.255.255.29810: UDP, length 366
10:23:40.710304 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:41.007820 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:41.382658 IP 10.10.1.55.34427 > 255.255.255.255.29810: UDP, length 366
10:23:41.730240 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:42.650306 ARP, Request who-has 10.10.1.58 tell _gateway, length 46
10:23:42.733678 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:42.752593 IP programming-lab-13.45626 > dns.google.domain: 54914+ [1au] PTR? 58.1.10.10.in-addr.arpa. (52)
10:23:42.769468 IP dns.google.domain > programming-lab-13.45626: 54914 NXDomain 0/0/1 (52)
10:23:42.769585 IP programming-lab-13.45626 > dns.google.domain: 54914+ PTR? 58.1.10.10.in-addr.arpa. (41)
10:23:42.785129 IP dns.google.domain > programming-lab-13.45626: 54914 NXDomain 0/0/0 (41)
10:23:43.007703 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:43.657019 IP 10.10.1.53.60634 > 255.255.255.255.29810: UDP, length 366
10:23:43.736805 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:44.094877 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:23:44.750171 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:44.824234 IP 10.10.1.52.56339 > 255.255.255.255.29810: UDP, length 366
10:23:45.007517 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:45.753754 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:46.606875 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:46.757097 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:46.969923 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:47.007774 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:47.607583 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:47.763747 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:47.956508 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:48.767109 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:49.007575 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:49.095115 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:23:49.770435 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:50.769171 IP 10.10.1.54.42734 > 255.255.255.255.29810: UDP, length 366
10:23:50.787166 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:51.007835 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:51.486232 IP 10.10.1.55.34427 > 255.255.255.255.29810: UDP, length 366
10:23:51.790531 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:52.793765 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:53.007900 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:53.760453 IP 10.10.1.53.60634 > 255.255.255.255.29810: UDP, length 366
10:23:53.800374 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:54.095534 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:23:54.803689 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:54.927646 IP 10.10.1.52.56339 > 255.255.255.255.29810: UDP, length 366
10:23:55.007567 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:55.807085 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:56.827244 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:57.007889 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:57.607867 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:57.830470 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:57.964132 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:58.608666 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:58.833990 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:23:58.959169 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:23:59.007679 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:23:59.095221 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:23:59.850593 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:00.574758 IP 10.10.1.78.47136 > 239.255.255.250.1900: UDP, length 419
10:24:00.574760 IP 10.10.1.78.47136 > 239.255.255.250.1900: UDP, length 491
10:24:00.574900 IP 10.10.1.78.47136 > 239.255.255.250.1900: UDP, length 428
10:24:00.640723 IP programming-lab-13.46037 > dns.google.domain: 25342+ [1au] PTR? 250.255.255.239.in-addr.arpa. (57)
10:24:00.656070 IP dns.google.domain > programming-lab-13.46037: 25342 NXDomain 0/1/1 (114)
10:24:00.656224 IP programming-lab-13.46037 > dns.google.domain: 25342+ PTR? 250.255.255.239.in-addr.arpa. (46)
10:24:00.670499 IP dns.google.domain > programming-lab-13.46037: 25342 NXDomain 0/1/0 (103)
10:24:00.670943 IP programming-lab-13.40452 > dns.google.domain: 2001+ [1au] PTR? 78.1.10.10.in-addr.arpa. (52)
10:24:00.686498 IP dns.google.domain > programming-lab-13.40452: 2001 NXDomain 0/0/1 (52)
10:24:00.686609 IP programming-lab-13.40452 > dns.google.domain: 2001+ PTR? 78.1.10.10.in-addr.arpa. (41)
10:24:00.700936 IP dns.google.domain > programming-lab-13.40452: 2001 NXDomain 0/0/0 (41)
10:24:00.826047 IP 10.10.1.78.47136 > 239.255.255.250.1900: UDP, length 428
10:24:00.826049 IP 10.10.1.78.47136 > 239.255.255.250.1900: UDP, length 491
10:24:00.826050 IP 10.10.1.78.47136 > 239.255.255.250.1900: UDP, length 419
10:24:00.854022 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:00.868740 IP 10.10.1.54.42734 > 255.255.255.255.29810: UDP, length 366
10:24:01.007854 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:01.602314 IP 10.10.1.55.34427 > 255.255.255.255.29810: UDP, length 366
10:24:01.857205 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:01.907316 ARP, Request who-has 10.10.1.106 tell 10.10.1.95, length 46
10:24:01.992620 IP programming-lab-13.56674 > dns.google.domain: 61827+ [1au] PTR? 106.1.10.10.in-addr.arpa. (53)
10:24:02.008766 IP dns.google.domain > programming-lab-13.56674: 61827 NXDomain 0/0/1 (53)
10:24:02.008887 IP programming-lab-13.56674 > dns.google.domain: 61827+ PTR? 106.1.10.10.in-addr.arpa. (42)
10:24:02.023791 IP dns.google.domain > programming-lab-13.56674: 61827 NXDomain 0/0/0 (42)
10:24:02.024192 IP programming-lab-13.33053 > dns.google.domain: 51589+ [1au] PTR? 95.1.10.10.in-addr.arpa. (52)
10:24:02.040259 IP dns.google.domain > programming-lab-13.33053: 51589 NXDomain 0/0/1 (52)
10:24:02.040360 IP programming-lab-13.33053 > dns.google.domain: 51589+ PTR? 95.1.10.10.in-addr.arpa. (41)
10:24:02.054322 IP dns.google.domain > programming-lab-13.33053: 51589 NXDomain 0/0/0 (41)
10:24:02.867357 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:03.007811 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:03.870733 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:03.890516 IP 10.10.1.53.60634 > 255.255.255.255.29810: UDP, length 366
10:24:04.095223 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:24:04.874115 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:05.007969 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:05.064205 IP 10.10.1.52.56339 > 255.255.255.255.29810: UDP, length 366
10:24:05.880595 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:06.535129 IP6 fe80::83b6:b393:c599:59a > ip6-allrouters: ICMP6, router solicitation, length 8
10:24:06.607269 CDPv2, ttl: 180s, Device-ID '20cfae126f31'
	  0x0000:  0000 0001 0101 cc00 04c0 a801 fe
	  0x0000:  6769 3132
	  0x0000:  0000 0029
	  0x0000:  332e 302e 302e 3639
	  0x0000:  4369 7363 6f20 4342 5333 3530 2d32 3450
	  0x0010:  2d34 4720 2850 4944 3a43 4253 3335 302d
	  0x0020:  3234 502d 3447 292d 5653 44
	  0x0000:  000a
	  0x0000:  01
	  0x0000:  00
	  0x0000:  00
	  0x0000:  7377 6974 6368 3132 3666 3331
	  0x0000:  0000 7da5 0000 7530 ffff ffff, length 165
10:24:06.883893 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:07.007713 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:07.887495 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:08.609034 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:08.907465 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:08.955526 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:09.007704 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:09.095332 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:24:09.622872 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:09.910863 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:09.955549 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:10.535548 IP6 fe80::22cf:aeff:fe12:7e5f.dhcpv6-client > ff02::1:2.dhcpv6-server: dhcp6 solicit
10:24:10.624628 IP programming-lab-13.36094 > dns.google.domain: 51029+ [1au] PTR? 2.0.0.0.1.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.2.0.f.f.ip6.arpa. (101)
10:24:10.914089 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:10.989085 IP 10.10.1.54.42734 > 255.255.255.255.29810: UDP, length 366
10:24:11.008059 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:11.716186 IP 10.10.1.55.34427 > 255.255.255.255.29810: UDP, length 366
10:24:11.920852 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:12.924182 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:13.007893 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:13.927581 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:15.940962 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:16.088279 ARP, Request who-has _gateway tell programming-lab-13, length 28
10:24:16.088463 ARP, Reply _gateway is-at 00:90:7f:a0:ba:47 (oui Unknown), length 46
10:24:16.944349 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:17.007933 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:17.960938 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:18.964341 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:19.008009 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:19.095308 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:24:19.331587 IP programming-lab-13.58165 > dns.google.domain: 10895+ [1au] A? connectivity-check.ubuntu.com. (58)
10:24:19.331806 IP programming-lab-13.56991 > dns.google.domain: 2563+ [1au] AAAA? connectivity-check.ubuntu.com. (58)
10:24:19.348503 IP dns.google.domain > programming-lab-13.58165: 10895 6/0/1 A 185.125.190.101, A 185.125.190.99, A 91.189.91.97, A 185.125.190.100, A 91.189.91.96, A 91.189.91.98 (154)
10:24:19.348505 IP dns.google.domain > programming-lab-13.56991: 2563 6/0/1 AAAA 2620:2d:4000:1::1101, AAAA 2620:2d:4002:1::197, AAAA 2620:2d:4000:1::1099, AAAA 2620:2d:4000:1::1100, AAAA 2620:2d:4002:1::198, AAAA 2620:2d:4002:1::196 (226)
10:24:19.349021 IP programming-lab-13.48440 > connectivity-check-ubuntu-com-2.ps5.canonical.com.http: Flags [S], seq 3271268637, win 64240, options [mss 1460,sackOK,TS val 807633309 ecr 0,nop,wscale 7], length 0
10:24:19.349474 IP connectivity-check-ubuntu-com-2.ps5.canonical.com.http > programming-lab-13.48440: Flags [S.], seq 1894028937, ack 3271268638, win 32768, options [mss 1400,sackOK,TS val 151273 ecr 807633309,nop,wscale 5], length 0
10:24:19.349496 IP programming-lab-13.48440 > connectivity-check-ubuntu-com-2.ps5.canonical.com.http: Flags [.], ack 1, win 502, options [nop,nop,TS val 807633310 ecr 151273], length 0
10:24:19.349530 IP programming-lab-13.48440 > connectivity-check-ubuntu-com-2.ps5.canonical.com.http: Flags [P.], seq 1:88, ack 1, win 502, options [nop,nop,TS val 807633310 ecr 151273], length 87: HTTP: GET / HTTP/1.1
10:24:19.349673 IP connectivity-check-ubuntu-com-2.ps5.canonical.com.http > programming-lab-13.48440: Flags [.], ack 88, win 1024, options [nop,nop,TS val 151273 ecr 807633310], length 0
10:24:19.360594 IP programming-lab-13.32864 > dns.google.domain: 25451+ [1au] PTR? 101.190.125.185.in-addr.arpa. (57)
10:24:19.384537 IP dns.google.domain > programming-lab-13.32864: 25451 1/0/1 PTR connectivity-check-ubuntu-com-2.ps5.canonical.com. (120)
10:24:19.623173 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:19.669966 IP connectivity-check-ubuntu-com-2.ps5.canonical.com.http > programming-lab-13.48440: Flags [P.], seq 1:115, ack 88, win 1024, options [nop,nop,TS val 151369 ecr 807633310], length 114: HTTP: HTTP/1.1 204 No Content
10:24:19.669968 IP connectivity-check-ubuntu-com-2.ps5.canonical.com.http > programming-lab-13.48440: Flags [F.], seq 115, ack 88, win 1024, options [nop,nop,TS val 151369 ecr 807633310], length 0
10:24:19.670028 IP programming-lab-13.48440 > connectivity-check-ubuntu-com-2.ps5.canonical.com.http: Flags [.], ack 115, win 502, options [nop,nop,TS val 807633630 ecr 151369], length 0
10:24:19.670097 IP programming-lab-13.48440 > connectivity-check-ubuntu-com-2.ps5.canonical.com.http: Flags [F.], seq 88, ack 116, win 502, options [nop,nop,TS val 807633630 ecr 151369], length 0
10:24:19.670300 IP connectivity-check-ubuntu-com-2.ps5.canonical.com.http > programming-lab-13.48440: Flags [.], ack 89, win 1024, options [nop,nop,TS val 151369 ecr 807633630], length 0
10:24:19.956048 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:19.967637 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:20.623934 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:20.956049 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:20.977737 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:21.007970 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:21.092660 IP 10.10.1.54.42734 > 255.255.255.255.29810: UDP, length 366
10:24:21.816120 IP 10.10.1.55.34427 > 255.255.255.255.29810: UDP, length 366
10:24:21.981091 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:22.984415 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:23.007815 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:23.991112 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:24.080332 IP 10.10.1.53.60634 > 255.255.255.255.29810: UDP, length 366
10:24:24.095536 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:24:24.357763 ARP, Request who-has programming-lab-13 tell _gateway, length 46
10:24:24.357782 ARP, Reply programming-lab-13 is-at f4:6b:8c:8d:10:93 (oui Unknown), length 28
10:24:24.994498 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:25.007862 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:25.244151 IP 10.10.1.52.56339 > 255.255.255.255.29810: UDP, length 366
10:24:25.997622 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:27.008459 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:27.054398 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:28.057858 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:29.008580 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:29.061105 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:29.095560 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:24:30.067901 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:30.629233 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:30.967592 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:31.008086 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:31.071196 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:31.188845 IP 10.10.1.54.42734 > 255.255.255.255.29810: UDP, length 366
10:24:31.630214 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:31.916019 IP 10.10.1.55.34427 > 255.255.255.255.29810: UDP, length 366
10:24:31.956528 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:32.074404 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:32.742980 IP lb-140-82-112-26-iad.github.com.https > programming-lab-13.43938: Flags [P.], seq 391064189:391064215, ack 3985599465, win 1540, options [nop,nop,TS val 155291 ecr 2031753445], length 26
10:24:32.743110 IP programming-lab-13.43938 > lb-140-82-112-26-iad.github.com.https: Flags [P.], seq 1:31, ack 26, win 573, options [nop,nop,TS val 2031813445 ecr 155291], length 30
10:24:32.743294 IP lb-140-82-112-26-iad.github.com.https > programming-lab-13.43938: Flags [.], ack 31, win 1540, options [nop,nop,TS val 155291 ecr 2031813445], length 0
10:24:32.776756 IP programming-lab-13.32881 > dns.google.domain: 41707+ [1au] PTR? 26.112.82.140.in-addr.arpa. (55)
10:24:32.793752 IP dns.google.domain > programming-lab-13.32881: 41707 1/0/1 PTR lb-140-82-112-26-iad.github.com. (100)
10:24:33.008142 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:33.087988 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:33.300918 IP 10.10.1.113.52294 > 239.255.255.250.1900: UDP, length 173
10:24:33.400657 IP programming-lab-13.35407 > dns.google.domain: 58816+ [1au] PTR? 113.1.10.10.in-addr.arpa. (53)
10:24:33.415449 IP dns.google.domain > programming-lab-13.35407: 58816 NXDomain 0/0/1 (53)
10:24:33.415561 IP programming-lab-13.35407 > dns.google.domain: 58816+ PTR? 113.1.10.10.in-addr.arpa. (42)
10:24:33.429883 IP dns.google.domain > programming-lab-13.35407: 58816 NXDomain 0/0/0 (42)
10:24:34.091287 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:34.095517 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:24:34.186659 IP 10.10.1.53.60634 > 255.255.255.255.29810: UDP, length 366
10:24:34.301457 IP 10.10.1.113.52294 > 239.255.255.250.1900: UDP, length 173
10:24:35.008102 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:35.094634 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:35.302660 IP 10.10.1.113.52294 > 239.255.255.250.1900: UDP, length 173
10:24:35.357809 IP 10.10.1.52.56339 > 255.255.255.255.29810: UDP, length 366
10:24:36.114677 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:36.303864 IP 10.10.1.113.52294 > 239.255.255.250.1900: UDP, length 173
10:24:37.008062 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:37.118043 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:38.121261 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:39.008105 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:39.095713 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:24:39.164476 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:40.168031 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:41.008040 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:41.171393 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:41.308810 IP 10.10.1.54.42734 > 255.255.255.255.29810: UDP, length 366
10:24:41.630276 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:41.800934 IP 10.10.1.97.36182 > 239.255.255.250.1900: UDP, length 171
10:24:41.824734 IP programming-lab-13.59360 > dns.google.domain: 44061+ [1au] PTR? 97.1.10.10.in-addr.arpa. (52)
10:24:41.846255 IP dns.google.domain > programming-lab-13.59360: 44061 NXDomain 0/0/1 (52)
10:24:41.846365 IP programming-lab-13.59360 > dns.google.domain: 44061+ PTR? 97.1.10.10.in-addr.arpa. (41)
10:24:41.862467 IP dns.google.domain > programming-lab-13.59360: 44061 NXDomain 0/0/0 (41)
10:24:41.957019 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:42.015886 IP 10.10.1.55.34427 > 255.255.255.255.29810: UDP, length 366
10:24:42.228161 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:42.633081 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:42.802010 IP 10.10.1.97.36182 > 239.255.255.250.1900: UDP, length 171
10:24:42.957029 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:43.008242 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:43.231453 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:43.803295 IP 10.10.1.97.36182 > 239.255.255.250.1900: UDP, length 171
10:24:44.095793 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:24:44.234779 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:44.276805 IP 10.10.1.53.60634 > 255.255.255.255.29810: UDP, length 366
10:24:44.804835 IP 10.10.1.97.36182 > 239.255.255.250.1900: UDP, length 171
10:24:45.011475 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:45.278181 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:45.447486 IP 10.10.1.52.56339 > 255.255.255.255.29810: UDP, length 366
10:24:45.544379 IP6 fe80::f18:9ab:b006:775a.mdns > ff02::fb.mdns: 0 [2q] PTR (QM)? _ipp._tcp.local. PTR (QM)? _ipps._tcp.local. (45)
10:24:45.544381 IP 10.10.1.102.mdns > mdns.mcast.net.mdns: 0 [2q] PTR (QM)? _ipp._tcp.local. PTR (QM)? _ipps._tcp.local. (45)
10:24:45.568864 IP programming-lab-13.40676 > dns.google.domain: 45435+ [1au] PTR? b.f.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.2.0.f.f.ip6.arpa. (101)
10:24:45.583936 IP dns.google.domain > programming-lab-13.40676: 45435 NXDomain 0/1/1 (165)
10:24:45.584061 IP programming-lab-13.40676 > dns.google.domain: 45435+ PTR? b.f.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.2.0.f.f.ip6.arpa. (90)
10:24:45.626768 IP dns.google.domain > programming-lab-13.40676: 45435 NXDomain 0/1/0 (154)
10:24:45.627628 IP programming-lab-13.59563 > dns.google.domain: 54494+ [1au] PTR? 102.1.10.10.in-addr.arpa. (53)
10:24:45.642142 IP dns.google.domain > programming-lab-13.59563: 54494 NXDomain 0/0/1 (53)
10:24:45.642259 IP programming-lab-13.59563 > dns.google.domain: 54494+ PTR? 102.1.10.10.in-addr.arpa. (42)
10:24:45.657019 IP dns.google.domain > programming-lab-13.59563: 54494 NXDomain 0/0/0 (42)
10:24:46.281519 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:47.007941 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:47.284898 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:48.311555 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:49.008233 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:49.095863 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:24:49.314910 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:50.318304 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:51.008216 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:51.334977 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:51.418713 IP 10.10.1.54.42734 > 255.255.255.255.29810: UDP, length 366
10:24:52.115836 IP 10.10.1.55.34427 > 255.255.255.255.29810: UDP, length 366
10:24:52.338124 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:52.645510 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:52.966417 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:53.008268 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:53.341394 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:53.661093 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:53.957493 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:24:54.095875 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:24:54.381665 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:54.386670 IP 10.10.1.53.60634 > 255.255.255.255.29810: UDP, length 366
10:24:55.008181 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:55.385043 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:55.543833 IP 10.10.1.52.56339 > 255.255.255.255.29810: UDP, length 366
10:24:56.388388 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:56.804337 IP6 fe80::216f:12f0:35e0:34f3 > ip6-allrouters: ICMP6, router solicitation, length 8
10:24:57.008255 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:57.398364 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:58.401719 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:24:59.008332 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:24:59.095949 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:24:59.405135 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:00.043254 ARP, Request who-has 10.10.1.83 tell 10.10.1.95, length 46
10:25:00.128728 IP programming-lab-13.45008 > dns.google.domain: 29826+ [1au] PTR? 83.1.10.10.in-addr.arpa. (52)
10:25:00.143258 IP dns.google.domain > programming-lab-13.45008: 29826 NXDomain 0/0/1 (52)
10:25:00.143373 IP programming-lab-13.45008 > dns.google.domain: 29826+ PTR? 83.1.10.10.in-addr.arpa. (41)
10:25:00.157758 IP dns.google.domain > programming-lab-13.45008: 29826 NXDomain 0/0/0 (41)
10:25:00.411769 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:01.008257 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:01.415142 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:01.532380 IP 10.10.1.54.42734 > 255.255.255.255.29810: UDP, length 366
10:25:02.215819 IP 10.10.1.55.34427 > 255.255.255.255.29810: UDP, length 366
10:25:02.418473 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:03.008294 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:03.448339 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:03.661167 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:03.957952 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:04.096029 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:25:04.451871 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:04.486766 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:25:04.673398 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:04.959056 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:05.008442 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:05.158516 ARP, Request who-has programming-lab-13 tell _gateway, length 46
10:25:05.158535 ARP, Reply programming-lab-13 is-at f4:6b:8c:8d:10:93 (oui Unknown), length 28
10:25:05.455206 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:05.643843 IP 10.10.1.52.56339 > 255.255.255.255.29810: UDP, length 366
10:25:05.918623 IP6 fe80::b27e:1e1e:30ab:f580 > ip6-allrouters: ICMP6, router solicitation, length 8
10:25:06.478561 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:06.607657 CDPv2, ttl: 180s, Device-ID '20cfae126f31'
	  0x0000:  0000 0001 0101 cc00 04c0 a801 fe
	  0x0000:  6769 3132
	  0x0000:  0000 0029
	  0x0000:  332e 302e 302e 3639
	  0x0000:  4369 7363 6f20 4342 5333 3530 2d32 3450
	  0x0010:  2d34 4720 2850 4944 3a43 4253 3335 302d
	  0x0020:  3234 502d 3447 292d 5653 44
	  0x0000:  000a
	  0x0000:  01
	  0x0000:  00
	  0x0000:  00
	  0x0000:  7377 6974 6368 3132 3666 3331
	  0x0000:  0000 7da5 0000 7530 ffff ffff, length 165
10:25:07.008423 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:07.481869 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:08.485254 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:09.008493 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:09.096092 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:25:09.495261 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:10.034548 IP6 fe80::c8bd:5875:9bbb:63ce.mdns > ff02::fb.mdns: 0 [7q] PTR (QM)? _ftp._tcp.local. PTR (QM)? _nfs._tcp.local. PTR (QM)? _afpovertcp._tcp.local. PTR (QM)? _smb._tcp.local. PTR (QM)? _sftp-ssh._tcp.local. PTR (QM)? _webdavs._tcp.local. PTR (QM)? _webdav._tcp.local. (118)
10:25:10.034550 IP 10.10.1.91.mdns > mdns.mcast.net.mdns: 0 [7q] PTR (QM)? _ftp._tcp.local. PTR (QM)? _nfs._tcp.local. PTR (QM)? _afpovertcp._tcp.local. PTR (QM)? _smb._tcp.local. PTR (QM)? _sftp-ssh._tcp.local. PTR (QM)? _webdavs._tcp.local. PTR (QM)? _webdav._tcp.local. (118)
10:25:10.113238 IP programming-lab-13.46266 > dns.google.domain: 50768+ [1au] PTR? 91.1.10.10.in-addr.arpa. (52)
10:25:10.128698 IP dns.google.domain > programming-lab-13.46266: 50768 NXDomain 0/0/1 (52)
10:25:10.128813 IP programming-lab-13.46266 > dns.google.domain: 50768+ PTR? 91.1.10.10.in-addr.arpa. (41)
10:25:10.143888 IP dns.google.domain > programming-lab-13.46266: 50768 NXDomain 0/0/0 (41)
10:25:10.498595 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:11.008425 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:11.501955 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:11.632374 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:25:12.315810 IP 10.10.1.55.34427 > 255.255.255.255.29810: UDP, length 366
10:25:12.575097 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:13.008561 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:13.578642 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:14.096045 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:25:14.582059 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:14.590279 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:25:14.678920 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:14.959644 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:15.008470 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:15.598671 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:15.679688 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:15.763602 IP 10.10.1.52.56339 > 255.255.255.255.29810: UDP, length 366
10:25:15.965987 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:16.602041 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:17.008279 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:17.605460 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:18.688783 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:19.008485 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:19.096122 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:25:19.692101 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:20.695294 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:21.008529 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:21.708879 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:21.742320 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:25:22.415736 IP 10.10.1.55.34427 > 255.255.255.255.29810: UDP, length 366
10:25:22.712190 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:23.008268 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:23.715541 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:24.096211 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:25:24.670374 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:25:24.745503 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:25.008527 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:25.679977 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:25.748708 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:25.883792 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:25:25.965953 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:26.691213 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:26.752304 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:26.966645 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:27.008292 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:27.765716 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:28.768997 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:29.008434 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:29.096217 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:25:29.772316 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:30.789026 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:31.008446 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:31.792341 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:31.838540 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:25:32.512272 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:25:32.742989 IP lb-140-82-112-26-iad.github.com.https > programming-lab-13.43938: Flags [P.], seq 26:52, ack 31, win 1540, options [nop,nop,TS val 173291 ecr 2031813445], length 26
10:25:32.743119 IP programming-lab-13.43938 > lb-140-82-112-26-iad.github.com.https: Flags [P.], seq 31:61, ack 52, win 573, options [nop,nop,TS val 2031873445 ecr 173291], length 30
10:25:32.743285 IP lb-140-82-112-26-iad.github.com.https > programming-lab-13.43938: Flags [.], ack 61, win 1540, options [nop,nop,TS val 173291 ecr 2031873445], length 0
10:25:32.795504 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:33.008522 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:33.819023 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:34.096257 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:25:34.776679 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:25:34.822391 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:35.008513 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:35.759121 IP6 fe80::473c:4db4:e972:e1a5 > ip6-allrouters: ICMP6, router solicitation, length 8
10:25:35.825755 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:35.997481 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:25:36.691586 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:36.862419 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:36.970694 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:37.008494 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:37.692355 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:37.865737 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:37.964511 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:38.008242 ARP, Request who-has _gateway tell programming-lab-13, length 28
10:25:38.008396 ARP, Reply _gateway is-at 00:90:7f:a0:ba:47 (oui Unknown), length 46
10:25:38.869158 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:39.008565 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:39.096413 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:25:39.902570 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:40.905915 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:41.008565 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:41.909001 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:41.938611 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:25:42.631744 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:25:42.915892 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:43.008459 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:43.919096 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:44.096446 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:25:44.900294 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:25:44.922316 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:45.008336 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:45.929030 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:46.107268 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:25:46.932433 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:47.008616 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:47.700246 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:47.855002 ARP, Request who-has 10.10.1.93 tell 10.10.1.95, length 46
10:25:47.864654 IP programming-lab-13.39568 > dns.google.domain: 56538+ [1au] PTR? 93.1.10.10.in-addr.arpa. (52)
10:25:47.879839 IP dns.google.domain > programming-lab-13.39568: 56538 NXDomain 0/0/1 (52)
10:25:47.879956 IP programming-lab-13.39568 > dns.google.domain: 56538+ PTR? 93.1.10.10.in-addr.arpa. (41)
10:25:47.894238 IP dns.google.domain > programming-lab-13.39568: 56538 NXDomain 0/0/0 (41)
10:25:47.935795 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:47.959694 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:48.332943 ARP, Request who-has 10.10.1.119 tell 10.10.1.107, length 46
10:25:48.701079 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:48.961504 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:48.995955 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:49.008414 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:49.033110 ARP, Request who-has 10.10.1.118 tell 10.10.1.107, length 46
10:25:49.096539 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:25:49.112739 IP programming-lab-13.56025 > dns.google.domain: 50393+ [1au] PTR? 118.1.10.10.in-addr.arpa. (53)
10:25:49.128331 IP dns.google.domain > programming-lab-13.56025: 50393 NXDomain 0/0/1 (53)
10:25:49.128443 IP programming-lab-13.56025 > dns.google.domain: 50393+ PTR? 118.1.10.10.in-addr.arpa. (42)
10:25:49.142469 IP dns.google.domain > programming-lab-13.56025: 50393 NXDomain 0/0/0 (42)
10:25:49.999295 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:51.002657 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:51.008553 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:52.012698 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:52.028484 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:25:52.741853 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:25:52.892670 ARP, Request who-has programming-lab-13 tell _gateway, length 46
10:25:52.892690 ARP, Reply programming-lab-13 is-at f4:6b:8c:8d:10:93 (oui Unknown), length 28
10:25:53.008643 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:53.016002 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:54.019436 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:54.096534 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:25:55.006408 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:25:55.008414 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:55.042752 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:56.046155 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:56.247397 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:25:57.008623 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:57.049459 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:58.099300 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:58.233585 ARP, Request who-has 10.10.1.93 tell 10.10.1.83, length 46
10:25:58.701368 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:58.960385 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:59.008570 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:25:59.096455 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:25:59.102817 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:25:59.712430 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:25:59.960253 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:00.106406 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:00.716786 IP6 fe80::22cf:aeff:fe12:7e5f.dhcpv6-client > ff02::1:2.dhcpv6-server: dhcp6 solicit
10:26:01.008582 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:01.116231 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:02.119585 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:02.152132 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:26:02.845319 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:26:03.008796 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:03.122639 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:04.096617 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:26:04.139594 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:04.406894 IP6 fe80::22cf:aeff:fe12:7e5f.dhcpv6-client > ff02::1:2.dhcpv6-server: dhcp6 inf-req
10:26:05.008764 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:05.106215 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:26:05.142933 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:06.146320 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:06.357248 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:26:06.608014 CDPv2, ttl: 180s, Device-ID '20cfae126f31'
	  0x0000:  0000 0001 0101 cc00 04c0 a801 fe
	  0x0000:  6769 3132
	  0x0000:  0000 0029
	  0x0000:  332e 302e 302e 3639
	  0x0000:  4369 7363 6f20 4342 5333 3530 2d32 3450
	  0x0010:  2d34 4720 2850 4944 3a43 4253 3335 302d
	  0x0020:  3234 502d 3447 292d 5653 44
	  0x0000:  000a
	  0x0000:  01
	  0x0000:  00
	  0x0000:  00
	  0x0000:  7377 6974 6368 3132 3666 3331
	  0x0000:  0000 7da5 0000 7530 ffff ffff, length 165
10:26:07.008638 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:07.159624 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:08.162947 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:09.008704 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:09.096726 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:26:09.166319 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:09.712944 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:09.976332 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:10.183062 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:10.709653 ARP, Request who-has 10.10.1.129 tell _gateway, length 46
10:26:10.714584 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:10.744722 IP programming-lab-13.43054 > dns.google.domain: 29255+ [1au] PTR? 129.1.10.10.in-addr.arpa. (53)
10:26:10.760709 IP dns.google.domain > programming-lab-13.43054: 29255 NXDomain 0/0/1 (53)
10:26:10.760819 IP programming-lab-13.43054 > dns.google.domain: 29255+ PTR? 129.1.10.10.in-addr.arpa. (42)
10:26:10.776345 IP dns.google.domain > programming-lab-13.43054: 29255 NXDomain 0/0/0 (42)
10:26:10.960714 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:11.008772 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:11.186340 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:11.638911 IP6 fe80::aee3:f64e:8b04:2ea0 > ip6-allrouters: ICMP6, router solicitation, length 8
10:26:12.189718 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:12.248105 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:26:12.961741 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:26:13.008833 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:13.229692 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:14.096520 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:26:14.233060 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:14.746551 IP 192.168.1.216 > all-systems.mcast.net: ICMP router advertisement lifetime 30:00 1: {192.168.1.216 0}, length 16
10:26:14.800767 IP programming-lab-13.34418 > dns.google.domain: 59260+ [1au] PTR? 1.0.0.224.in-addr.arpa. (51)
10:26:14.816517 IP dns.google.domain > programming-lab-13.34418: 59260 1/0/1 PTR all-systems.mcast.net. (86)
10:26:15.008608 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:15.186430 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:26:15.236470 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:16.243075 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:16.453704 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:26:17.008590 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:17.246482 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:18.249871 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:19.008792 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:19.096799 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:26:19.256328 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:20.259855 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:20.715012 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:20.970822 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:21.008668 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:21.263203 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:21.719760 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:21.966727 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:22.319878 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:22.361748 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:26:23.008775 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:23.055243 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:26:23.323234 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:24.096915 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:26:24.326351 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:25.008725 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:25.276462 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:26:25.369918 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:26.373331 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:26.547309 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:26:27.008797 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:27.376679 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:28.406694 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:29.008829 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:29.096997 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:26:29.410048 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:30.413362 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:31.008762 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:31.433371 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:31.720145 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:31.967821 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:32.436532 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:32.458200 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:26:32.720937 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:32.742749 IP lb-140-82-112-26-iad.github.com.https > programming-lab-13.43938: Flags [P.], seq 52:78, ack 61, win 1540, options [nop,nop,TS val 191290 ecr 2031873445], length 26
10:26:32.742881 IP programming-lab-13.43938 > lb-140-82-112-26-iad.github.com.https: Flags [P.], seq 61:91, ack 78, win 573, options [nop,nop,TS val 2031933445 ecr 191290], length 30
10:26:32.743094 IP lb-140-82-112-26-iad.github.com.https > programming-lab-13.43938: Flags [.], ack 91, win 1540, options [nop,nop,TS val 191290 ecr 2031933445], length 0
10:26:32.961792 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:33.008799 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:33.155093 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:26:33.305099 IP 10.10.1.113.34038 > 239.255.255.250.1900: UDP, length 173
10:26:33.440086 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:34.097015 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:26:34.305750 IP 10.10.1.113.34038 > 239.255.255.250.1900: UDP, length 173
10:26:34.473420 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:35.008903 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:35.306944 IP 10.10.1.113.34038 > 239.255.255.250.1900: UDP, length 173
10:26:35.389976 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:26:35.476815 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:36.308177 IP 10.10.1.113.34038 > 239.255.255.250.1900: UDP, length 173
10:26:36.479962 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:36.643286 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:26:37.008876 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:37.486850 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:37.746803 ARP, Request who-has programming-lab-13 tell _gateway, length 46
10:26:37.746822 ARP, Reply programming-lab-13 is-at f4:6b:8c:8d:10:93 (oui Unknown), length 28
10:26:37.912252 ARP, Request who-has _gateway tell programming-lab-13, length 28
10:26:37.912403 ARP, Reply _gateway is-at 00:90:7f:a0:ba:47 (oui Unknown), length 46
10:26:38.490149 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:39.008916 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:39.097171 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:26:39.493525 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:40.540209 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:41.008852 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:41.543543 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:41.804571 IP 10.10.1.97.38490 > 239.255.255.250.1900: UDP, length 171
10:26:42.546931 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:42.551712 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:26:42.735214 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:42.804844 IP 10.10.1.97.38490 > 239.255.255.250.1900: UDP, length 171
10:26:42.963717 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:43.008803 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:43.061085 ARP, Request who-has 10.10.1.91 tell 10.10.1.95, length 46
10:26:43.254954 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:26:43.560249 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:43.745861 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:43.805702 IP 10.10.1.97.38490 > 239.255.255.250.1900: UDP, length 171
10:26:43.972832 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:44.097115 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:26:44.563582 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:44.808070 IP 10.10.1.97.38490 > 239.255.255.250.1900: UDP, length 171
10:26:45.008830 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:45.490064 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:26:45.566912 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:46.573635 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:46.753458 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:26:47.009199 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:47.342141 ARP, Request who-has 10.10.1.103 tell 10.10.1.74, length 46
10:26:47.352746 IP programming-lab-13.45763 > dns.google.domain: 47413+ [1au] PTR? 103.1.10.10.in-addr.arpa. (53)
10:26:47.368767 IP dns.google.domain > programming-lab-13.45763: 47413 NXDomain 0/0/1 (53)
10:26:47.368877 IP programming-lab-13.45763 > dns.google.domain: 47413+ PTR? 103.1.10.10.in-addr.arpa. (42)
10:26:47.383799 IP dns.google.domain > programming-lab-13.45763: 47413 NXDomain 0/0/0 (42)
10:26:47.384203 IP programming-lab-13.56467 > dns.google.domain: 25861+ [1au] PTR? 74.1.10.10.in-addr.arpa. (52)
10:26:47.400197 IP dns.google.domain > programming-lab-13.56467: 25861 NXDomain 0/0/1 (52)
10:26:47.400310 IP programming-lab-13.56467 > dns.google.domain: 25861+ PTR? 74.1.10.10.in-addr.arpa. (41)
10:26:47.415456 IP dns.google.domain > programming-lab-13.56467: 25861 NXDomain 0/0/0 (41)
10:26:47.576993 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:48.580357 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:49.008823 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:49.097126 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:26:49.610326 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:50.613700 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:51.008998 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:51.617001 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:52.630438 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:52.657995 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:26:53.008937 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:53.344967 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:26:53.633792 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:53.752797 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:53.962550 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:54.097147 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:26:54.637026 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:54.768677 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:54.968325 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:26:55.008906 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:55.586039 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:26:55.693979 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:56.697161 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:56.877115 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:26:57.008949 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:57.700509 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:58.717161 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:26:59.008797 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:26:59.097214 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:26:59.720547 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:00.590023 IP 10.10.1.78.47136 > 239.255.255.250.1900: UDP, length 419
10:27:00.590025 IP 10.10.1.78.47136 > 239.255.255.250.1900: UDP, length 491
10:27:00.590167 IP 10.10.1.78.47136 > 239.255.255.250.1900: UDP, length 428
10:27:00.723847 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:00.841032 IP 10.10.1.78.47136 > 239.255.255.250.1900: UDP, length 428
10:27:00.841064 IP 10.10.1.78.47136 > 239.255.255.250.1900: UDP, length 491
10:27:00.841130 IP 10.10.1.78.47136 > 239.255.255.250.1900: UDP, length 419
10:27:01.009004 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:01.747263 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:02.187469 IP 93.243.107.34.bc.googleusercontent.com.https > programming-lab-13.58162: Flags [P.], seq 1089519996:1089520020, ack 1051241357, win 1540, options [nop,nop,TS val 200124 ecr 4071318659], length 24
10:27:02.187599 IP programming-lab-13.58162 > 93.243.107.34.bc.googleusercontent.com.https: Flags [P.], seq 1:29, ack 24, win 531, options [nop,nop,TS val 4071618917 ecr 200124], length 28
10:27:02.187777 IP 93.243.107.34.bc.googleusercontent.com.https > programming-lab-13.58162: Flags [.], ack 29, win 1540, options [nop,nop,TS val 200124 ecr 4071618917], length 0
10:27:02.224755 IP programming-lab-13.42674 > dns.google.domain: 5881+ [1au] PTR? 93.243.107.34.in-addr.arpa. (55)
10:27:02.239802 IP dns.google.domain > programming-lab-13.42674: 5881 1/0/1 PTR 93.243.107.34.bc.googleusercontent.com. (107)
10:27:02.750599 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:02.758094 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:27:03.008996 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:03.454849 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:27:03.753940 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:04.097263 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:27:04.760607 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:04.774013 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:04.966864 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:05.009020 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:05.679843 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:27:05.763938 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:05.790033 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:05.963192 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:06.608302 CDPv2, ttl: 180s, Device-ID '20cfae126f31'
	  0x0000:  0000 0001 0101 cc00 04c0 a801 fe
	  0x0000:  6769 3132
	  0x0000:  0000 0029
	  0x0000:  332e 302e 302e 3639
	  0x0000:  4369 7363 6f20 4342 5333 3530 2d32 3450
	  0x0010:  2d34 4720 2850 4944 3a43 4253 3335 302d
	  0x0020:  3234 502d 3447 292d 5653 44
	  0x0000:  000a
	  0x0000:  01
	  0x0000:  00
	  0x0000:  00
	  0x0000:  7377 6974 6368 3132 3666 3331
	  0x0000:  0000 7da5 0000 7530 ffff ffff, length 165
10:27:06.767094 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:06.976977 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:27:07.008825 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:07.783940 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:08.787328 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:09.008959 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:09.097435 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:27:09.790739 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:10.820650 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:11.008996 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:11.824034 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:12.827455 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:12.871602 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:27:13.009079 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:13.544708 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:27:13.900791 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:14.097345 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:27:14.903957 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:15.009043 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:15.776099 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:27:15.805643 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:15.907296 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:15.963469 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:16.822240 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:16.940781 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:16.963660 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:17.008822 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:17.076940 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:27:17.944173 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:18.947507 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:19.009040 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:19.097399 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:27:19.957531 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:20.960899 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:21.009032 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:21.964211 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:22.980731 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:22.981398 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:27:23.008789 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:23.644646 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:27:23.984246 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:24.097407 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:27:24.987619 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:25.009047 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:25.876037 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:27:26.057753 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:26.831628 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:26.964043 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:27.009136 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:27.060923 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:27.186860 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:27:27.836088 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:27.964114 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:28.064350 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:29.009084 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:29.084264 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:29.097568 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:27:30.087676 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:31.009039 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:31.090973 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:32.134489 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:32.743339 IP lb-140-82-112-26-iad.github.com.https > programming-lab-13.43938: Flags [P.], seq 78:104, ack 91, win 1540, options [nop,nop,TS val 209290 ecr 2031933445], length 26
10:27:32.743470 IP programming-lab-13.43938 > lb-140-82-112-26-iad.github.com.https: Flags [P.], seq 91:121, ack 104, win 573, options [nop,nop,TS val 2031993446 ecr 209290], length 30
10:27:32.743924 IP lb-140-82-112-26-iad.github.com.https > programming-lab-13.43938: Flags [.], ack 121, win 1540, options [nop,nop,TS val 209290 ecr 2031993446], length 0
10:27:33.009611 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:33.091541 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:27:33.137742 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:33.744550 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:27:34.097497 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:27:34.141065 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:35.009142 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:35.154386 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:35.969600 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:27:36.157605 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:37.009207 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:37.161050 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:37.276753 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:27:37.747737 ARP, Request who-has programming-lab-13 tell _gateway, length 46
10:27:37.747756 ARP, Reply programming-lab-13 is-at f4:6b:8c:8d:10:93 (oui Unknown), length 28
10:27:37.836102 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:37.976178 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:38.187816 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:38.837061 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:38.976335 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:39.009195 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:39.097438 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:27:39.190948 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:40.194503 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:41.009227 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:41.207864 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:42.211172 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:43.009181 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:43.187787 IP 10.10.1.54.54124 > 255.255.255.255.29810: UDP, length 366
10:27:43.214547 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:43.840850 IP 10.10.1.55.51531 > 255.255.255.255.29810: UDP, length 366
10:27:44.097649 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:27:44.221351 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:45.009122 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:45.224509 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:46.079628 IP 10.10.1.53.53755 > 255.255.255.255.29810: UDP, length 366
10:27:46.227930 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:47.009275 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:47.234676 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:47.376754 IP 10.10.1.52.59217 > 255.255.255.255.29810: UDP, length 366
10:27:48.237995 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
10:27:48.848892 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:48.964999 IP 10.10.1.50 > 224.0.0.22: igmp v3 report, 1 group record(s)
10:27:49.009153 STP 802.1w, Rapid STP, Flags [Learn, Forward, Agreement], bridge-id 8000.20:cf:ae:12:6f:31.800c, length 36
10:27:49.097689 IP 192.168.1.216.mdns > mdns.mcast.net.mdns: 0- [0q] 1/0/0 TXT "type=0" "version=1" "refresh-age-timeout=0" "priority=6" "refresh-flag=0" "root-mac-address=20:cf:ae:12:7e:5f" "cost=0" "transm-address=192.168.1.216" "transm-interface=100000" "voice-vlan-id=1" "voice-vlan-vpt=5" "voice-vlan-dscp=46" "md5-auth=01acf7396d224da8a0f1c3974eb6fb5216" (321)
10:27:49.241293 ARP, Request who-has 10.10.1.5 tell _gateway, length 46
^C
881 packets captured
938 packets received by filter
57 packets dropped by kernel
mtech@programming-lab-13:~/Desktop$ 

mtech@programming-lab-13:~/Desktop$ sudo apt install python3.10-venv
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages were automatically installed and are no longer required:
  libffi7 libpython2-stdlib libpython2.7-minimal libpython2.7-stdlib python2 python2-minimal python2.7 python2.7-minimal
Use 'sudo apt autoremove' to remove them.
The following additional packages will be installed:
  python3-pip-whl python3-setuptools-whl
The following NEW packages will be installed:
  python3-pip-whl python3-setuptools-whl python3.10-venv
0 upgraded, 3 newly installed, 0 to remove and 148 not upgraded.
Need to get 2,478 kB of archives.
After this operation, 2,891 kB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://in.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 python3-pip-whl all 22.0.2+dfsg-1ubuntu0.7 [1,683 kB]
Get:2 http://in.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 python3-setuptools-whl all 59.6.0-1.2ubuntu0.22.04.3 [789 kB]
Get:3 http://in.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 python3.10-venv amd64 3.10.12-1~22.04.16 [5,724 B]
Fetched 2,478 kB in 3s (807 kB/s)               
Selecting previously unselected package python3-pip-whl.
(Reading database ... 262589 files and directories currently installed.)
Preparing to unpack .../python3-pip-whl_22.0.2+dfsg-1ubuntu0.7_all.deb ...
Unpacking python3-pip-whl (22.0.2+dfsg-1ubuntu0.7) ...
Selecting previously unselected package python3-setuptools-whl.
Preparing to unpack .../python3-setuptools-whl_59.6.0-1.2ubuntu0.22.04.3_all.deb ...
Unpacking python3-setuptools-whl (59.6.0-1.2ubuntu0.22.04.3) ...
Selecting previously unselected package python3.10-venv.
Preparing to unpack .../python3.10-venv_3.10.12-1~22.04.16_amd64.deb ...
Unpacking python3.10-venv (3.10.12-1~22.04.16) ...
Setting up python3-setuptools-whl (59.6.0-1.2ubuntu0.22.04.3) ...
Setting up python3-pip-whl (22.0.2+dfsg-1ubuntu0.7) ...
Setting up python3.10-venv (3.10.12-1~22.04.16) ...
mtech@programming-lab-13:~/Desktop$ python3 -m venv speed
mtech@programming-lab-13:~/Desktop$ source speed/bin/activate
(speed) mtech@programming-lab-13:~/Desktop$ speedtest-cli
Command 'speedtest-cli' not found, but can be installed with:
sudo snap install speedtest-cli  # version 2.1.3+pkg-d3a7, or
sudo apt  install speedtest-cli  # version 2.1.3-2
See 'snap info speedtest-cli' for additional versions.
(speed) mtech@programming-lab-13:~/Desktop$ sudo apt install speedtest-cli
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages were automatically installed and are no longer required:
  libffi7 libpython2-stdlib libpython2.7-minimal libpython2.7-stdlib python2 python2-minimal python2.7 python2.7-minimal
Use 'sudo apt autoremove' to remove them.
The following NEW packages will be installed:
  speedtest-cli
0 upgraded, 1 newly installed, 0 to remove and 148 not upgraded.
Need to get 24.1 kB of archives.
After this operation, 106 kB of additional disk space will be used.
Get:1 http://in.archive.ubuntu.com/ubuntu jammy/universe amd64 speedtest-cli all 2.1.3-2 [24.1 kB]
Fetched 24.1 kB in 1s (26.8 kB/s)        
Selecting previously unselected package speedtest-cli.
(Reading database ... 262604 files and directories currently installed.)
Preparing to unpack .../speedtest-cli_2.1.3-2_all.deb ...
Unpacking speedtest-cli (2.1.3-2) ...
Setting up speedtest-cli (2.1.3-2) ...
Processing triggers for man-db (2.10.2-1) ...
(speed) mtech@programming-lab-13:~/Desktop$ speedtest-cli
Retrieving speedtest.net configuration...
Testing from BSNL (117.250.233.252)...
Retrieving speedtest.net server list...
Selecting best server based on ping...
Hosted by Cherrinet - K Net Solutions Pvt Ltd (Salem) [268.27 km]: 69.634 ms
Testing download speed................................................................................
Download: 30.61 Mbit/s
Testing upload speed......................................................................................................
Upload: 10.01 Mbit/s
