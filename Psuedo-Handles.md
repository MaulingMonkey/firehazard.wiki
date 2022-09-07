Psuedo-handles:
*   Cannot and need not be `CloseHandle()`d
*   Cannot be `Duplicate{Handle,Token,TokenEx}()`d (just copy the psuedo-handle as appropriate?)
*   Are typically not a multiple of 4, although `GetCurrentProcessToken()` can be.

| Value | From |
| ----- | ---- |
| -1 | [GetCurrentProcess](https://docs.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getcurrentprocess)
| -2 | [GetCurrentThread](https://docs.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getcurrentthread)
| -3 | GetCurrentSession
| -4 | [GetCurrentProcessToken](https://docs.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getcurrentprocesstoken)
| -5 | [GetCurrentThreadToken](https://docs.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getcurrentthreadtoken)
| -6 | [GetCurrentThreadEffectiveToken](https://docs.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getcurrentthreadeffectivetoken)

### References
*   <https://docs.microsoft.com/en-us/windows/win32/secauthz/access-tokens>
*   <https://docs.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getcurrentprocesstoken>