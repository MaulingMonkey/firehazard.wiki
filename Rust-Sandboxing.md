# Rust `core` / `no_std` / `no_main` / no dlls required permissions

For loading some of the most basic system DLLs, it's useful to spawn with:
* `SeChangeNotifyPrivilege`
* `S-1-1-0` "Everyone" enabled + restricted

This allows access to `/KnownDlls` / `kernel32.dll` and prevents pre-main `STATUS_ACCESS_DENIED`.  All of this can be thrown away once initialized.



# Rust `std`-required permissions

* `Low` integrity level
* `SeChangeNotifyPrivilege`
* Enabled + Restricted:
  | SID            | Desc |
  | -------------- | ---- |
  | `S-1-5-21-???` | User SID
  | `S-1-5-32-545` | Users
  | `S-1-1-0`      | Everyone
  | `S-1-5-5-?-??` | Logon Session SID

This allows init and use of `BCryptGenRandom` from cryptbase.dll, which is used for initialization of hashmap seeding.
Most of this can be thrown away once initialized, but keeping the user or session SID is necessary to safely seed hashmaps on new threads.




# Child Process

## Lowering to final integrity level

Pre-main dll initializing threads may need higher integrity levels than the final process token.
Resorting to `SetThreadToken` from the parent process via debugger APIs is super awkward, and may not suffice for all use cases.
While it's possible for the parent process to lower the integrity level of the token, doing so seems to trigger `STATUS_BAD_IMPERSONATION_LEVEL`s unless properly coordinated with the child process.  It's easier to simply have the child process open it's own process token and lower it's integrity level.

## Other

The following can be thrown away in the child process instead of the parent if it's more convenient to do so:
* Privileges
* ???
