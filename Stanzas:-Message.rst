Stanzas: Message
================

Creating a Message Stanza:
--------------------------
```python
msg = sleekxmpp.Message()
msg['type'] # can be "", "normal", "chat", "headline", "error", "groupchat"
msg['to']   # can be JID or any combination of "usernode@serverdomain/resource"
msg['from'] # same as to
msg['id']   # any string
msg['body'] # any string (the plain text message body)
msg['subject'] # any string
msg['mucroom'] # return only object that returns the room if type is groupchat 
               # -- same as msg['from'].bare
msg['mucnick'] # return only object that returns the nickname of the user 
               # who sent the message if type is groupchat
               # -- same as msg['from'].resource
```

**Plugins:** [[HTML-IM|http://github.com/fritzy/SleekXMPP/tree/master/sleekxmpp/stanza/htmlim.py]] 
[[XEP-0071|http://xmpp.org/extensions/xep-0071.html]]

``msg['html']['body']`` can be cElementTree Element. Will wrap in
``{http://www.w3.org/1999/xhtml}body`` for you if you don't include it. Returns
``{http://www.w3.org/1999/xhtml}body`` Element w/ children.
