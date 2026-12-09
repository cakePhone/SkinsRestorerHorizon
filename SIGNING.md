# Release signing

Every `.hmod` release asset is signed with
[minisign](https://jedisct1.github.io/minisign/), with a `.minisig` beside it
in the release.

The project's public key is:

```text
RWRHsQhWQuIBjLbOrvIQU5q/h0C4Hr/l/iqILCorlZEut4IZZqyoP41g
```

Verify a download with:

```sh
minisign -V -P RWRHsQhWQuIBjLbOrvIQU5q/h0C4Hr/l/iqILCorlZEut4IZZqyoP41g \
  -m skinsrestorer-1.0.2.hmod \
  -x skinsrestorer-1.0.2.hmod.minisig
```

The secret key is kept outside this repository, readable only by its owner.
The registry entry pins the same public key, so a later version signed with
another key is refused.

To sign a new package (the secret key stays off this repository):

```sh
minisign -S -s <secret key file> -m skinsrestorer-<version>.hmod
```
