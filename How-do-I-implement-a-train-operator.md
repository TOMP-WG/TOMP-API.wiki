Q: How to implement a Train operator?<br>
A: There are a few specific items to take into account implementing a train TO. Per module:<br>
Planning phase (scenario: you cannot reserve chairs)<br>
* you have to use composite-legs when planning overlaps.<br>
Booking phase<br>
* In case you can deliver an access token (QR code or other), you can put it into the booking response in 
<pre>
</pre>