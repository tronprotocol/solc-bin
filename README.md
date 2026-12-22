# tron-solc-bin

This repository contains current and historical builds of the [TRON Solidity Compiler](https://github.com/tronprotocol/solidity).

## Integrity Check

Builds are signed with a GPG key pair. Verify a build with the public key for its version. In each key below, the `sub` key signs the builds and the `pub` key is the primary key that certifies it:

- Up to and including 0.8.34:
  ```
  pub: 07B2 3298 AEA4 E006 BD9A 42DE 785F B96D 2C7C 3CA5
  sub: 1254 F859 D2B1 BD9F 66E7 107D F859 BCB4 4A28 290B
  uid: build@tron.network
  ```
- After 0.8.34:
  ```
  pub: EF0D EC5E 3371 0887 3D7F 6CD8 F250 6255 6682 1CF5
  sub: A00C 68FF 75A2 E766 F17F 4E89 5537 B049 7A79 1BAA
  uid: build@tron.network
  ```

The new key is confirmed by a [migration statement](./gpg-transition.asc) signed with the old key. To verify it, download the file and run:

```
$ gpg --keyserver hkps://keyserver.ubuntu.com --recv-keys 1254F859D2B1BD9F66E7107DF859BCB44A28290B
$ gpg --verify gpg-transition.asc
```

The output should contain `Good signature` and `using RSA key 1254F859D2B1BD9F66E7107DF859BCB44A28290B`, the old signing subkey, and the new keys named in the statement should match the fingerprints above. From January 3, 2027, gpg also prints `Note: This key has expired!`. This is expected, as the statement was signed before the old signing subkey expired.

### Install GPG

If you have already installed GPG, please skip this step. If not, please refer to the following command to install it on MacOS:

```
$ brew install gpg
```

On Debian, Ubuntu and other Linux distributions:

```
$ sudo apt install gpg
```

### Import public key

If you have imported the public key before, please skip this step, just import the public key once.

Import the public key for the build's version from the GPG public key server. For builds up to and including 0.8.34:

```
$ gpg --keyserver hkps://keyserver.ubuntu.com --recv-keys 1254F859D2B1BD9F66E7107DF859BCB44A28290B
```

For builds after 0.8.34:

```
$ gpg --keyserver hkps://keyserver.ubuntu.com --recv-keys EF0DEC5E337108873D7F6CD8F250625566821CF5
```

If the import was successful, you will see the return result like this:

```
gpg: key 785FB96D2C7C3CA5: public key “build_tron <build@tron.network>” imported
gpg: Total number processed: 1
gpg:        imported: 1
```

### Signature verification

For example, if the executable file of a certain version is `solc-macosx-amd64-v0.8.18+commit.f18bedfe` and the signature file is `solc-macosx-amd64-v0.8.18+commit.f18bedfe.sig`, the signature verification command is:

```
$ gpg --verify solc-macosx-amd64-v0.8.18+commit.f18bedfe.sig solc-macosx-amd64-v0.8.18+commit.f18bedfe
```

If the signature verification is passed, the following will be returned:

```
gpg: Signature made Fri. 21/ 7 17:07:02 2023 CST
gpg:        using RSA key 1254F859D2B1BD9F66E7107DF859BCB44A28290B
gpg: Good signature from “build_tron <build@tron.network>” [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
gpg:     There is no indication that the signature belongs to the owner.
Primary key fingerprint: 07B2 3298 AEA4 E006 BD9A  42DE 785F B96D 2C7C 3CA5
Subkey fingerprint: 1254 F859 D2B1 BD9F 66E7 107D F859 BCB4 4A28 290B
```

For builds after 0.8.34, the fingerprints are those of the new key. From January 3, 2027, builds signed with the old key also show `Note: This key has expired!`. This is expected.

If the verification fails, it will display the words `gpg: BAD signature from “build_tron <build@tron.network>”`.
