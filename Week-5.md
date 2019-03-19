## ECN+ as Proposed by RFC 5562

  We try to modify RFC 3168 to allow TCP SYN/ACK packets to be ECN-Capable.
  RFC 3168 specifies that a host MUST NOT set ECT on SYN or SYN-ACK packets.RFC 5562 specifes that a TCP node may respond to an initial ECN-setup SYN packet by setting ECT in the responding ECN-setup SYN/ACK packet, indicating to routers that the SYN/ACK packet is ECN-Capable.  This allows a congested router along the path to mark the packet instead of dropping the packet as an indication of congestion.
  If the initiator (node A) receives a SYN/ACK packet that has been ECN-marked by the congested router, with the CE codepoint set.  The initiator responds to the ECN-marked SYN/ACK packet by setting the ECN-Echo flag in the TCP header of the responding ACK packet.

## Reason for not making TCP SYN packet ECN capable(Flooding Attacks)
 The ECN-Capable codepoint in TCP SYN packets could be misused by malicious clients to "improve" the well-known TCP SYN attack by setting an ECN-Capable codepoint in TCP SYN packets, a malicious host might be able to inject a large number of TCP SYN packets through a potentially congested ECN-enabled router, congesting it even further.
   For this reason, TCP SYN packet must not have the ECN-Capable codepoint in the IP header set.

  But,setting an ECN-Capable codepoint in the responding TCP SYN/ACK packets does not raise any new or additional security vulnerabilities.  For example, provoking hosts to send SYN/ACK packets to a third party in order to perform a "SYN/ACK flood" attack would be highly inefficient.  Third parties would immediately drop such packets, since they would know that they didn't generate the TCP SYN packets in the first place.  


## Advantages of using ECN+

   The measurements from [ECN+] show that setting an ECN-Capable codepoint in the IP packet header in TCP SYN/ACK packets systematically improves performance with all evaluated AQM schemes.When SYN/ACK packets at a congested router are ECN-marked instead of dropped, this can avoid a long initial retransmission timeout,improving the response time for the affected flow dramatically.