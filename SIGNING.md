# Release signing

Every `.hmod` release asset is signed with
[minisign](https://jedisct1.github.io/minisign/), with a `.minisig` beside it
in the release.

The project's public key is:

```text
RWQH/7QtOnKr5qdhJBhe/Xf0F86wwwJquzuHadiNTHAUqQrJUfF/9Lri
```

Verify a download with:

```sh
minisign -V -P RWQH/7QtOnKr5qdhJBhe/Xf0F86wwwJquzuHadiNTHAUqQrJUfF/9Lri \
  -m skinsrestorer-1.0.1.hmod \
  -x skinsrestorer-1.0.1.hmod.minisig
```

The secret key is not in this repository. The registry entry pins the same
public key, so a later version signed with another key is refused.

To sign a new package (the secret key stays off this repository):

```sh
minisign -S -s <secret key file> -m skinsrestorer-<version>.hmod
```
