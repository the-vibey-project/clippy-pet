# Package signing keys

These are the public keys for Clippy Pet's planned package repositories. They are published early so
you can check and pin them first.

No release file is signed with either key yet. To check a release today, follow
[Verify downloads](../../docs/packages/verify.md).

## GPG key, for apt and rpm

- **File:** `clippy-pet-signing.gpg.asc`
- **Will sign:** the apt and rpm repository indexes (`InRelease` and `repomd`)
- **Type:** RSA-4096, expires 2028-08-16
- **Fingerprint:** `49B2 46A2 9CD4 0801 4D5C  1EEE 57F1 8C00 88A5 8920`
- **Identity:**
  `Adam Matthew Steinberger (Clippy Pet package signing) <adam@matthewsteinberger.com>`

To import it on Debian or Ubuntu:

```sh
key=clippy-pet-signing.gpg.asc
site=https://the-vibey-project.github.io/clippy-pet
curl -fsSL "$site/keys/$key" | gpg --dearmor \
  | sudo tee /etc/apt/keyrings/clippy-pet.gpg > /dev/null
```

## RSA key, for Alpine

- **File:** `clippy-pet-signing.apk.rsa.pub`
- **Will sign:** the Alpine `apk` repository
- **Key name:** `adam@matthewsteinberger.com-6a834891`

Alpine expects that key name as the filename under `/etc/apk/keys/`. The `.apk` files on the releases
page are not signed with it yet, so the [Linux guide](../../docs/packages/linux.md) uses
`--allow-untrusted`.

## Private keys

Both private keys are stored as GitHub Actions secrets and are never committed. The secrets are
`GPG_PRIVATE_KEY`, `GPG_PASSPHRASE` and `APK_PRIVATE_KEY`.
