# Rust `core` / `no_std` / `no_main` / no dlls required permissions

For loading some of the most basic system DLLs, it's useful to spawn with:
* `SeChangeNotifyPrivilege`
* Enabled + Restricted:
  | SID            | Desc     | For |
  | -------------- | -------- | --- |
  | `S-1-5-32-545` | Users    | ...if dynamically linking the CRT
  | `S-1-1-0`      | Everyone | `/KnownDlls` (even if no DLLs are linked)

All of this can be thrown away once initialized.  You'll typically see `STATUS_ACCESS_DENIED` (`/KnownDlls`) or `STATUS_DLL_NOT_FOUND` (can't find CRT DLL) with lesser permissions.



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
Most of this can be thrown away once initialized, but keeping the user or session SID is necessary to safely seed hashmaps on new threads, at least on rust 1.63.0 (more recent may safely fall back on RtlGenRandom / SystemFunction036)
* [rust-lang/rust@1.63.0: std/src/sys/windows/rand.rs: panic location](https://github.com/rust-lang/rust/blob/1.63.0/library/std/src/sys/windows/rand.rs#L16)
* [rust-lang/rust@master: srd/src/sys/windows/rand.rs](https://github.com/rust-lang/rust/blob/master/library/std/src/sys/windows/rand.rs)




# Child Process

Consider building with:
```toml
# .cargo/config.toml
[target.x86_64-pc-windows-msvc]
rustflags = [
    "-Ccontrol-flow-guard=checks",   # extra security checks
    "-Ctarget-feature=+crt-static",  # require fewer permissions (don't need to find CRT DLL)
]

[target.i686-pc-windows-msvc]
# ...
```
You can test if this was done by checking `cfg!(target_feature = "crt-static")`

## Lowering to final integrity level

Pre-main dll initializing threads may need higher integrity levels than the final process token.
Resorting to `SetThreadToken` from the parent process via debugger APIs is super awkward, and may not suffice for all use cases.
While it's possible for the parent process to lower the integrity level of the token, doing so seems to trigger `STATUS_BAD_IMPERSONATION_LEVEL`s unless properly coordinated with the child process.  It's easier to simply have the child process open it's own process token and lower it's integrity level.

## Other

The following can be thrown away in the child process instead of the parent if it's more convenient to do so:
* Privileges
* ???
