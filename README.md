# Scoop bucket for Nuvio Desktop

[![Tests](https://github.com/24mu13/scoop-nuvio/actions/workflows/ci.yml/badge.svg)](https://github.com/24mu13/scoop-nuvio/actions/workflows/ci.yml) [![Excavator](https://github.com/24mu13/scoop-nuvio/actions/workflows/excavator.yml/badge.svg)](https://github.com/24mu13/scoop-nuvio/actions/workflows/excavator.yml)

A [Scoop](https://scoop.sh) bucket for the 64-bit Windows build of
[Nuvio Desktop](https://github.com/NuvioMedia/NuvioDesktop).
Nuvio Desktop is beta software.

## Install

After this bucket is published at the URL below:

```pwsh
scoop bucket add nuvio https://github.com/24mu13/scoop-nuvio
scoop install nuvio/nuvio
```

This adds a **Nuvio** shortcut to the Start menu under Scoop Apps.
Scoop extracts the upstream MSI rather than running its installer.
Use `scoop update nuvio` to install new releases.

### Zscaler certificate

When using Zscaler, you may need to add its CA certificate to the custom certificate store of Nuvio.

- Download the Zscaler CA certificate and save it (e.g. `$env:APPDATA\zscaler_root_ca.cer`)
- Install JDK, e.g. using scoop:
    ```
    scoop bucket add java
    scoop install openjdk
    ```
- Add the certificate to the Nuvio JDK custom store:
    ```
    $store = "$env:USERPROFILE\scoop\apps\nuvio\current\runtime\lib\security\cacerts"

    keytool.exe -importcert -keystore $store -alias zscaler -file $cert "$env:APPDATA\zscaler_root_ca.cer"
    ```

See [Adding Custom Certificate to an Application Specific Trust Store](https://help.zscaler.com/zia/adding-custom-certificate-application-specific-trust-store).

## Updates

The manifest has `checkver` and `autoupdate`, and the Excavator workflow checks
for new Nuvio Desktop releases daily at 03:20 UTC and commits the updated
manifest (version, download URL, and SHA256 hash).

Push the workflow to the repository's default branch and ensure GitHub Actions
is enabled. The workflow requests `contents: write` and uses the built-in
`GITHUB_TOKEN`; no personal access token or extra secret is needed. Branch
protection or repository policies must allow its commits.

You can run it immediately from **Actions > Excavator > Run workflow**.
GitHub may delay scheduled runs, and disables scheduled workflows in public
repositories after 60 days without repository activity; re-enable the workflow
if that happens.

To update by hand, with Scoop installed:

```pwsh
.\bin\checkver.ps1 -App nuvio -Update
```

## Issues

Problems with the app itself belong in
[NuvioMedia/NuvioDesktop](https://github.com/NuvioMedia/NuvioDesktop/issues);
problems with installing it through Scoop belong here.
