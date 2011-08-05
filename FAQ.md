Q: I'm using Openfire, and I can't connect! Why is your library broken?  
A: After creating your XMPPClient instance (in this example,"xmpp"), set xmpp.ssl_version = ssl.PROTOCOL_SSLv3

Q: I'm not getting subscription events and/or auto_subscribe=True isn't working! What gives, SleekXMPP dudes?  
A: In the XMPP RFCs, you will not get roster notifications or presence subscription stanzas from the server unless you retrieve the roster first! Try get_roster() on the session_start event like the examples do.