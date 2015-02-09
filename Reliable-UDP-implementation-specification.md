The implementation follows a pure NAK-based approach.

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