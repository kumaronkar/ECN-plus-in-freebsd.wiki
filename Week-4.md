
##  ECN(Explicit Congestion Notification)
ECN(Explicit Congestion Notification) mechanism is used to  notify the sender that the router has experienced congestion in the network. 

##  Explicit Congestion Notification in IP and TCP header

Congestion can be notified to sender through marking packets rather than dropping them.This uses an ECN field in the IP header with two bits, making four ECN codepoints, '00' to '11'. ECN-Capable Transport (ECT) codepoints '10' and '01' are set by the data sender to indicate that the end-points of the transport protocol are ECN-capable, we call them ECT(0) and ECT(1) respectively.The not-ECT codepoint '00' indicates a packet that is not using ECN. The CE codepoint '11' is set by a router to indicate congestion to the end nodes. It also uses CE and CWR flags in TCP header for TCP-endpoint to TCP-endpoint signaling.
    When the sender sends ECN-capable packet and suppose router detects congestion and sets CE bit in IP header
to 1,when receiver receives this packet, it understands that congestion was experienced .it sets ECN Echo bit in the ACK packet.If the Echo bit is set the sender understands that it has to reduce its Congestion Window Size and by setting CWR field of next packet's TCP header, sender notifies the receiver that it has reduced the window.   
    TCP SYN and TCP SYN+ACK are used for establishing ECN and hence don't have ECN capability. Clearly TCP SYN and TCP SYN+ACK Packets get dropped during congestion.It affects the performance of transfer of lower no of packets.  


## TCP control packets(SYN and SYN/ACK) as proposed by RFC 3168

   We call a SYN packet with the ECE and CWR flags set an "ECN-setup SYN packet", and we call a SYN packet and  SYN-ACK packet with only the ECE flag set but the CWR flag not set an "ECN-setup SYN-ACK packet".
   For a SYN packet, the setting of both ECE and CWR in the ECN-setup SYN packet is defined as an indication that the sending TCP is ECN-Capable.An ECN-setup SYN-ACK packet is defined as an indication that the TCP transmitting the SYN-ACK packet is ECN-Capable.
    As RFC 3168, hosts must not set ECT on SYN or SYN-ACK packets. 
    Initiator(sender) sends an ECN-setup SYN packet, and Responder(receiver)sends an ECN-setup SYN-ACK packet.
    Since control packets are not made ECN capable, when they detect congestion, those packets are dropped.

