## SleekXMPP 1.1
Theme:  
[XEP-0302](http://xmpp.org/extensions/xep-0302.html) Compliance

Required:  

* [XEP-0163 Personal Eventing](http://xmpp.org/extensions/xep-0163.html) "PEP" plugin (for registering node interest and generating events) (in `develop` branch now)
    - Note that PEP can be used already with the existing plugins for XEPs 30, 115, and 60. This plugin is just for convenience.
    - The `develop` branch now also includes XEP-0080, XEP-0107, XEP-0108, XEP-0118, and XEP-0172.
* [XEP-0115 Entity Capabilities](http://xmpp.org/extensions/xep-0115.html) (In ``develop`` branch now)
* [XEP-0198 Stream Management](http://xmpp.org/extensions/xep-0198.html) (Preliminary support in ``develop`` branch now)
* [XEP-0237 Roster Versioning](http://xmpp.org/extensions/xep-0237.html) (In ``develop`` branch now)
    - XEP-0237 has been obsoleted by RFC 6121, so this will be included in SleekXMPP's core roster implementation instead of as a XEP plugin.
* [XEP-0054 vcard-temp](http://xmpp.org/extensions/xep-0054.html)
* [XEP-184 Message Delivery Receipts](http://xmpp.org/extensions/xep-0184.html) (in ``develop`` branch now)
* Audit to make sure plugins and core reports supported features to Service Discovery.
* Multi-User Chat plugin polish
* <del>Merge macdiesel's XEP-0047 In-Band File Transfer plugin</del> (An alternative implementation of XEP-0047 has been added to the ``develop`` branch instead)
* SSL validation improvements and extendability (pyopenssl soft-requirement)

Optional:  

* PyPy and Stackless-Python compatibility (Jython 2.6?)
* s2s router
* benchmarking
* IPv6 support (in ``develop`` branch, but needs more thorough testing)

## Active Branches
* `develop` - Contains what will be the next release of SleekXMPP.
* `experimental` - Contains experiments with refactoring XMLStream into smaller components, and an improved plugin system.