# Week 9 Lab Notes

1. **The switch's hello offered `base:1.1`, but your hand-typed session used `]]>]]>`. Why? What does `ncclient` use?**
   NETCONF `base:1.0` uses the `]]>]]>` end-of-message delimiter, whereas `base:1.1` uses chunked framing (`\n#<byte-length>\n...`) so XML payloads containing the literal string `]]>]]>` cannot prematurely terminate a message. Because our hand-typed `<hello>` only advertised `urn:ietf:params:netconf:base:1.0`, the switch negotiated down to `base:1.0` framing (`]]>]]>`). `ncclient` advertises `base:1.1` in its `<hello>`, so both sides negotiate `base:1.1` and use chunked framing.

2. **When would you rather get `create`'s `data-exists` error than `merge`'s silent success?**
   When allocating brand-new, unique resources (such as assigning a new VLAN ID, VRF, or customer circuit) where silently merging into an existing entry would collide with or overwrite someone else's active configuration. `merge` is better when enforcing desired state on a resource you already own.

3. **RESTCONF applied half your change in Step 3; gNMI applied none of it in Step 4. Which behaviour does automation that runs again and again want, and why?**
   Automation that runs repeatedly wants **gNMI's all-or-nothing atomic behavior**. If an automated run fails partway through, leaving half-applied state requires complex cleanup logic and leaves the network in an inconsistent state, whereas an atomic rejection leaves the device clean and safe to retry.

4. **The lock in Step 2 stopped RESTCONF too. Why must a device's locks apply across all its protocols?**
   NETCONF, RESTCONF, gNMI, and the CLI all read and write the same underlying datastore. If a NETCONF lock only blocked other NETCONF sessions, a concurrent RESTCONF or gNMI write could alter `<running/>` mid-transaction—invalidating NETCONF's validation checks or causing a confirmed-commit rollback to wipe out the other protocol's changes.

5. **Where in Week 10's automation at scale would you use a confirmed commit?**
   When pushing changes across a fleet that could sever management-plane connectivity to the switches themselves—such as updating management VLANs, routing protocols (BGP/OSPF), ACLs/firewall rules, or AAA/SSH policies. If a push cuts off reachability, the controller cannot send a rollback command, so the switch's local `confirmed-commit` timer automatically reverts the change instead of locking operators out.
