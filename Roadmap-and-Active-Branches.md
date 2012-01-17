## SleekXMPP 1.1
Theme:  
[XEP-0302](http://xmpp.org/extensions/xep-0302.html) Compliance

Required:  

* [XEP-0163 Personal Eventing](http://xmpp.org/extensions/xep-0163.html) "PEP" plugin (for registering node interest and generating events)
* [XEP-0115 Entity Capabilities](http://xmpp.org/extensions/xep-0115.html) (In ``develop`` branch now)
* [XEP-0198 Stream Management](http://xmpp.org/extensions/xep-0198.html)
* [XEP-0237 Roster Versioning](http://xmpp.org/extensions/xep-0237.html)
* [XEP-0054 vcard-temp](http://xmpp.org/extensions/xep-0054.html)
* [XEP-184 Message Delivery Receipts](http://xmpp.org/extensions/xep-0184.html)
* Audit to make sure plugins and core reports supported features to Service Discovery.
* Multi-User Chat plugin polish
* Merge macdiesel's XEP-0047 In-Band File Transfer plugin
* SSL validation improvements and extendability (pyopenssl soft-requirement)

Optional:  

* PyPy and Stackless-Python compatibility (Jython 2.6?)
* s2s router
* benchmarking
* IPv6 support

## Active Branches
* `develop` - Contains what will be the next release of SleekXMPP.