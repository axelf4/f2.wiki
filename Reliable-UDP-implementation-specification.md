The implementation follows a pure NAK-based approach. No flow or congestion control at the moment.

When the server sends a packet it sets the sequence number that is located in the end. If the packet is reliable it is stored at the index of the sequence number in an array.

If the client received a packet it first checks the sequence number. If it equals 0 then it's an unreliable packet - just handle it and continue. Otherwise, if it's not a NAK or a ping, the sequence number is compared against the last received packet's. If it is newer/more recent then mark every sequence number between the last and the just received as missing. Update the last received number and mark the packet as received.  
Then, til a packet has been received, send NAK:s to the server with the sequence number of the missing packet.

If the server receives a NAK-packet then it just resends the packet as in the array of sent packets. If all packets sent to the client get lost, then there would be no chance of telling if a packet was sent. Pings solve this problem by consisting of the sequence number of the last sent packet. They are also used for calculating RTT (Round Trip Time).

###Footer Format
Packets end with a footer.
```
     0               1
     0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |        Sequence number        |
    +-------------------------------+
```
 * **Sequence number**: (16) Ranges from 1 to 2<sup>16</sup>-3. If a sequence number equals 0 it is considered unreliable, 2<sup>16</sup>-1, a NAK and 2<sup>16</sup>-2, a ping.

Circular sequence numbers require a more sophisticated way of telling if a packet is newer. This algorithm solves that:  
```c
(seqno > lastReceived && seqno - lastReceived <= SEQNO_MAX / 2) ||  
(seqno < lastReceived && lastReceived - seqno > SEQNO_MAX / 2)
```