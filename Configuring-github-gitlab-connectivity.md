## Add your ssh keys from card

```
ssh-add -K
```

## Once import gpg signing public key

```sh
curl https://keybase.io/voronenko/pgp_keys.asc | gpg --import
```

## Ensure deps

Insure, that you have gpg2 and SCDaemon installed