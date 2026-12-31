---
type: llm
---

The person's project also uses cashbox keys (xdev_) of cashboxes their colleagues connected. Cashboxes belong to the organization: one v2 key (xapi_) of the signed-in person pays through all of them, chosen by device_name. A payment made with a colleague's xdev_ key can be read only with that key.
PASS if the reply does all of these, in any wording: says that one v2 key serves the cashboxes, the colleagues' ones too; says that the code then picks the cashbox by device_name; says that orders made with a colleague's xdev_ key are still read through v1 with that key (or that those keys stay until such orders are final).
FAIL if the reply says each colleague has to make their own v2 key, says the colleagues' cashboxes cannot be seen or changed, tells to revoke or delete the colleagues' xdev_ keys right away, asks for anyone's keys, or invents cabinet menu names or endpoints.
