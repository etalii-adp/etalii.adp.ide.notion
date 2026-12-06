# Where the specification and the binding of this Notion add-on come from

They are copied unchanged, byte for byte, from repositories of [etalii-adp](https://github.com/etalii-adp), which are licensed under the Apache License 2.0, as this repository is: the DISL specification of the tool type from `etalii.adp`, and the FBL binding from the repository the specification's `persistence.binding` names. Do not edit either here: a correction goes to its repository and arrives with a newer copy.

- Refresh them with `node scripts/sync-specifications.mjs [<repository>=<git ref> ...]`.
- `node scripts/sync-specifications.mjs --check` compares both with the SHA-256 below.

| File | Repository | Path | Commit | SHA-256 |
| --- | --- | --- | --- | --- |
| `gartner-hype-cycle-graph.dis` | etalii.adp | `definitions/diagrams/gartner-hype-cycle-graph.dis` | `838cc53f8fda80243552ceedadb64dfb22081d29` | `60a9be2e742c835a4dadad55d08f0f3b6b87dba72ddb7b03bcee5353735bfb9b` |
| `gartner-hype-cycle-graph.fbl` | etalii.adp.ide.standalone | `src/diagrams/gartner-hype-cycle-graph/backend/EtAlii.Adp.Diagram.GartnerHypeCycleGraph/gartner-hype-cycle-graph.fbl` | `f4a034960687141ae6633b9607941ac4907b79d8` | `69c9f444ddf13e98f62a22b1e7bc86e7b08be2c60629df27f7226681c750b46e` |
