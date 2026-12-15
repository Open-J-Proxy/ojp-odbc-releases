# OJP ODBC releases

This repository hosts release binaries for the Open J Proxy (OJP) ODBC
driver. The driver connects ODBC applications to an OJP server, which manages
connections to the database. Source code and full documentation are in the
[OJP repository](https://github.com/Open-J-Proxy/ojp).

## Download

Choose a release from the [releases page](https://github.com/Open-J-Proxy/ojp-odbc-releases/releases)
and download the archive for your operating system and **application's**
architecture, along with `SHA256SUMS`. Check the release notes for version
details and whether the release is a prerelease.

The current preview provides Linux x86_64 and aarch64, macOS Intel and Apple
Silicon, and Windows x64 and x86 archives. These are unsigned preview archives,
not signed installers or notarized macOS packages. Compatibility with older OS
versions, musl/Alpine and Windows ARM64 is not established.

## Verify and install

Compare the archive's SHA-256 hash with the corresponding entry in
`SHA256SUMS`. For example, for the 1.2.0-M2 preview:

```sh
# Linux
sha256sum ojp-odbc-1.2.0-M2-linux-x86_64.tar.gz

# macOS
shasum -a 256 ojp-odbc-1.2.0-M2-macos-arm64.tar.gz
```

On Windows, run `Get-FileHash -Algorithm SHA256 .\ojp-odbc-1.2.0-M2-windows-x64.zip`
in PowerShell. Substitute your downloaded archive name in these examples.
Do not install if the hash does not match.

Extract the archive. Linux and macOS require unixODBC and registration of the
extracted driver library. On Windows, open PowerShell as Administrator in the
extracted directory and run `.\install.ps1 -SourceDir64 .` for x64 or
`.\install.ps1 -SourceDir86 .` for x86. The host C/C++ runtime and ODBC Driver
Manager are system prerequisites.

See the [download and installation guide](https://github.com/Open-J-Proxy/ojp/blob/main/ojp-client-cpp-odbc/RELEASING.md#download-and-install)
and [driver registration and connection examples](https://github.com/Open-J-Proxy/ojp/blob/main/ojp-client-cpp-odbc/README.md#register-the-installed-driver)
for details.

## More information

- [ODBC driver documentation and source](https://github.com/Open-J-Proxy/ojp/tree/main/ojp-client-cpp-odbc)
- [OJP server setup and documentation](https://github.com/Open-J-Proxy/ojp)
- [Release process](https://github.com/Open-J-Proxy/ojp/blob/main/ojp-client-cpp-odbc/RELEASING.md)

## License

This repository is licensed under the [Apache License 2.0](LICENSE). Release
archives also include license notices for their dependencies.
