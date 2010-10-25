Roster Management
=================

Background
----------
In XMPP, the presence portion of the protocol is expressed through presence
subscriptions between entities. The list of all of these subscriptions is called
the roster, and you may think of it as a buddy list or contact list. Manually
managing the roster is usually unnecessary since it is done by the server
automatically when presence subscribe or unsubscribe requests are received and
accepted. However, roster entries may be placed into groups or even removed. In
those cases, manual management is needed.

**Note:** See [[Stanzas: Presence|http://wiki.github.com/fritzy/SleekXMPP/stanzas-presence]]
for more information on adding and removing subscriptions.

The Roster
----------
SleekXMPP builds and maintains a local roster based on roster items pushed
by the XMPP server. Getting an initial copy of the roster is done using
``self.getRoster()`` (where ``self`` is a ClientXMPP object),
and can then later be accessed with ``self.roster``. The structure for
the local roster is:

* ``self.roster['user@server']``
    The complete record for the subscription to ``'user@server'``.

* ``self.roster['user@server']['name']``
    The alias assigned to the roster entry to make it easier to identify the owner
    of the JID. For example, the name of the person using the subscribed JID.</td>

* ``self.roster['user@server']['subscription']``
    The subscription type defines the directions in which presence updates are
    broadcast. If the subscription type is ``'to'``, then the SleekXMPP agent
    will receive presence updates from ``user@server``, but ``user@server`` will
    not receive presence updates from the JID used by the SleekXMPP agent. The
    direction is reversed if the subscription type is ``'from'``. Only if the type
    is ``'both'`` will presence updates be mutually exchanged. No presence updates
    are broadcast when the type is ``'none'``. An additional type, ``'remove'``,
    is used for deleting a subscription and is described below.

    **Note:** If you are using the roster for deciding on message broadcasting
    recipients, be sure to ignore entries with a subscription type of ``'none'``.

* ``self.roster['user@server']['groups']``
    A list of groups that ``user@server`` has been placed into for ease of use
    and organization.

Updating an Entry
-----------------
Updating a roster item can be done at any time, but is usually done after a
subscription has been established.

```python
# Where self is a ClientXMPP object
self.rosterUpdate('romeo@montague.lit', name='Romeo', groups=['Montagues'])
```

The subscription type can be set as well using the ``subscription`` keyword
parameter. Some servers will issue the appropriate presence stanzas needed
to obtain the requested subscription state, but that behavior should not be
assumed.

Deleting an Entry
-----------------
Even after modifying a subscription to have a type of ``'none'``, the XMPP
server may still keep a record of it and include it in requests for the roster.
For clients that will be adding and removing subscriptions regularly and in
large numbers (such as a public bot), then removing obsolete entries is needed.
Updating a roster item to have a subscription type of ``'remove'`` will instruct
the server to delete the entry from its data store and not include it in future
roster requests.

```python
# Where self is a ClientXMPP object
self.delRosterItem('rosaline@capulet.lit')
# -or-
self.updateRoster('rosaline@capulet.lit', subscription='remove')
```
