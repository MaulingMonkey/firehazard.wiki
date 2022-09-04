| Mechanism | ?   | Desc |
| --------- | --- | ---- |
| [Mailslots](https://docs.microsoft.com/en-us/windows/win32/ipc/mailslots)                           | ❌  | Connectionless recieptless udp-ish 1-way messages and broadcasting
| [Anonymous Pipes](https://docs.microsoft.com/en-us/windows/win32/ipc/anonymous-pipes)               | ✔️  | 1-way bytewise tcp-ish messaging
| [Named Pipes](https://docs.microsoft.com/en-us/windows/win32/ipc/named-pipes)                       | ?   | 2-way bytewise or framed interleaved nonsense
| [Shared Memory](https://docs.microsoft.com/en-us/windows/win32/memory/creating-named-shared-memory) | ?  |
| Sockets | ❌ | Complicated to secure (SSH, HTTPS, certificates, ...)
| RPC | ❌ | Complicated?
| [Events](https://docs.microsoft.com/en-us/windows/win32/sync/event-objects) | ? | Simple signaling
| [Mutex](https://docs.microsoft.com/en-us/windows/win32/sync/mutex-objects) | ? | Simple mutual exclusion
| Files dropped in a polled folder | ? | Can queue offline
| [TerminateProcess](https://docs.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-terminateprocess) | | Brutal
| [GenerateConsoleCtrlEvent](https://docs.microsoft.com/en-us/windows/console/generateconsolectrlevent) | | Less brutal
| [BroadcastSystemMessage](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-broadcastsystemmessage) | | [WM_ENDSESSION](https://docs.microsoft.com/en-us/windows/win32/shutdown/system-shutdown-messages) <br> See also [RegisterServiceCtrlHandlerExA](https://docs.microsoft.com/en-us/windows/win32/api/winsvc/nf-winsvc-registerservicectrlhandlerexa)

### References
* [Communicating with desktop apps (Win32), NT services, or drivers](https://docs.microsoft.com/en-us/gaming/game-bar/guide/communicating-apps) (Xbox Game Bar)
* [Interprocess communication (IPC)](https://docs.microsoft.com/en-us/windows/uwp/communication/interprocess-communication) (UWP focused)