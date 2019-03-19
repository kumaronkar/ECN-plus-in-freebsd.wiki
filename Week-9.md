## Testing of ECN+ Project
* Step 1: Created host-only adapter in the VirtualBox

We had to perform 3-way handshake between 2 hosts to test ECN capability of TCP SYN/ACK packet.
So, we had to give two unique IP addresses to each host.So,we created a new network adapter(Host-only adapter).       Because While hosts were connected to NAT adapter IP addresses of both virtual host were same and we were unable to make connection between two hosts.

* Step 2: Cloning of FreeBSD machine

We cloned the FreeBSD machine into new FreeBSD virtual machine.
Because We had to perform 3-way handshake between 2 hosts so we needed another virtual machine.

  Now ,we have two FreeBSD virtual machines 

    Host A: Ip address: 192.168.56.4 as sender
    Host B: Ip address: 192.168.56.3 as receiver

* Step 3: Enabling ECN for ECN connection on FreeBSD

To enable ECN for both incoming and outgoing packets follow below command 
 
`sysctl net.inet.tcp.ecn.enable=1`

* Step 4: 3-way handshake between two hosts

Host B starts listening on port 22 through interface em1.
Now, Host A tries to connect to Host B or start 3-way handshake through below command on command-line of Host A.

`nc -zv 192.168.56.3 22`

Now, using tcpdump we captured transferred control packets between two hosts on Host B in tcp-syn-ack-ecn.pcap
using command `tcpdump -i em1 -s 65535 -w tcp-syn-ack-ecn.pcap`.then we opened this file in wireshark and validated that ECT code-point of TCP SYN/ACK packet's IP header was set and TCP SYN/ACK packet was ECN capable.

## TCP SYN/ACK Packet with ECT code-point set or ECN capable
![wireshark_connection](2.png)
3-way handshake between two hosts
![wireshark_ecn](1.png)
TCP SYN/ACK Packet with ECT code-point set to 1
