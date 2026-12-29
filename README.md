# eta-addons

Signed add-on binaries for ETA Player. This repository holds no source code: each add-on is built and signed in its own repository, and its releases are published here so ETA Player can download them.

## Releases

Releases are tagged `<addon>-v<version>`, for example `bae-core-v0.1.0`. Each release carries:

- the macOS binary (for BAE, a universal `libbae_ffi.dylib`, signed with ETA's key),
- the Windows binary (for BAE, `bae_ffi.dll`),
- `SHA256SUMS`, the SHA-256 of every file,
- `SHA256SUMS.sig`, ETA's signature of `SHA256SUMS`.

A release whose version is 0.x or has a `-` is a prerelease.

## How signature verification works

`SHA256SUMS.sig` is a detached signature made by `codesign` with ETA's key. It holds a CodeDirectory with the SHA-256 of `SHA256SUMS`, and a CMS signature of that CodeDirectory by ETA's certificate. (Earlier plans called this file `SHA256SUMS.p7s`; the file published here is `SHA256SUMS.sig`.)

Before loading an add-on, ETA Player checks:

1. the CMS signature matches the CodeDirectory,
2. the signer's certificate has ETA's SHA-256 fingerprint, below,
3. the CodeDirectory's hashes match `SHA256SUMS`,
4. every downloaded file matches its line in `SHA256SUMS`.

On a Mac, `codesign -v --detached SHA256SUMS.sig SHA256SUMS` checks the signature too. The format is described in `packaging/verify.sh` in [bae-core](https://github.com/etaaudio/bae-core), which does the same check with openssl.

ETA's certificate is self-signed (CN=ETA Audio 2026), so it is trusted by its fingerprint, not by a chain:

```
SHA-256: 3B:F3:12:67:79:69:D1:55:2D:E0:1A:63:41:FF:DB:EB:2A:C8:9A:68:21:45:1B:F5:67:0A:A0:BE:D0:1B:C8:EB
```

## License

The binaries here are redistributed under the license of the project that built them. The BAE add-on is under the Mozilla Public License 2.0, and its source is in [bae-core](https://github.com/etaaudio/bae-core). Nothing in this repository changes those terms.
