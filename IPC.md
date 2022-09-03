| Mechanism | ?   | Desc |
| --------- | --- | ---- |
| [Mailslots](https://docs.microsoft.com/en-us/windows/win32/ipc/mailslots)                           | ❌  | Connectionless recieptless udp-ish 1-way messages and broadcasting
| [Anonymous Pipes](https://docs.microsoft.com/en-us/windows/win32/ipc/anonymous-pipes)               | ✔️  | 1-way bytewise tcp-ish messaging
| [Named Pipes](https://docs.microsoft.com/en-us/windows/win32/ipc/named-pipes)                       | ?   | 2-way bytewise or framed interleaved nonsense
| [Shared Memory](https://docs.microsoft.com/en-us/windows/win32/memory/creating-named-shared-memory) | ?  |
| Sockets                                                                                             | ❌ | Complicated to secure (SSH, HTTPS, certificates, ...)
