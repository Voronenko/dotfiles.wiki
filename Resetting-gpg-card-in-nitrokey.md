Unfortunately, there is a bug in GnuPG older than 2.2.35 that affects the factory reset, see:

- [rGf808012ac2cf 3](https://dev.gnupg.org/rGf808012ac2cf67ec563da178d963f300a7f2564d)
- [Factory Reset fails on old gpg (2.2.21) · Issue #144 · Nitrokey/opcard-rs · GitHub 6](https://github.com/Nitrokey/opcard-rs/issues/144)

You can fix the problem by updating GnuPG or by using a different application to execute the factory reset, e. g. `openpgp-tool --erase` (from OpenSC) or `opgpcard factory-reset` (from [openpgp-card-tools 8](https://crates.io/crates/openpgp-card-tools)). We are also working on adding a command to `pynitrokey` to execute the factory reset to work around this issue, see: [Allow resetting opcard-rs · Issue #362 · Nitrokey/pynitrokey · GitHub](https://github.com/Nitrokey/pynitrokey/issues/362)


OpenSC package: 

```sh
sudo apt install opensc
```


