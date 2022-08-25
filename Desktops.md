## API Notes
* <https://docs.microsoft.com/en-us/windows/win32/winstation/window-stations>
* [CreateDesktopA] creates a mandatory Medium integrity desktop object by default, which cannot be specified as a Low or Untrusted integrity child process's [STARTUPINFOW]::lpDesktop without causing `STATUS_DLL_INIT_FAILED` when initializing `user32.dll`(?)
* [EnumDesktopsA] will enumerate **window stations** instead of desktops if passed `NULL` for `winsta`.
* Specifying an invalid [STARTUPINFOW]::lpDesktop will also cause `STATUS_DLL_INIT_FAILED` when initializing `user32.dll`(?)
* [SetThreadDesktop] does not affect the desktop used by new child processes started by the thread.  You must instead use [STARTUPINFOW]::lpDesktop.
* On my system, by default, the following desktops exist:
    * `WinSta0\Default`
    * `Service-0x0-21cd8$\Default`? (or similar)

[CreateDesktopA]:   https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-createdesktopa
[EnumDesktopsA]:    https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-enumdesktopsa
[SetThreadDesktop]: https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setthreaddesktop
[STARTUPINFOW]:     https://docs.microsoft.com/en-us/windows/win32/api/processthreadsapi/ns-processthreadsapi-startupinfow
