| Security Feature      | Parent | Child | Notes |
| --------------------- | ------ | ----- | ----- |
| Enable SIDs           | ✔️ | ❌ |
| Restrict SIDs         | ✔️ | ❌ |
| Privileges            | ✔️ | ✔️ | Remove from token, do not merely disable
| Integrity             | ⚠️ | ✔️ | Lowering process post-spawn token from parent seems fragile in practice
| Policies              | ✔️ | ⚠️ | Not all policies can be modified from a running child
| Desktop / Winsta      | ✔️ | ❌ | *Early* access by user32.dll (e.g. `DllMain`)
| Console               | ✔️ | ?  | AttachConsole can potentially reattach?
| Environment Variables | ✔️ | ❌ |
| Job                   | ✔️ | ? |
