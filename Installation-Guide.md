## General Info
Devious-WinRM should work on Windows, MacOS, and Linux, though it is most tested with Linux. Some Kerberos functionality will not work in Windows.

## Prerequistes
 On Linux, Kerberos needs to be installed: `sudo apt install gcc python3-dev libkrb5-dev krb5-pkinit`

For other distributions, refer to the [pypsrp README.md](https://github.com/jborean93/pypsrp?tab=readme-ov-file#kerberos-authentication)
On Windows/MacOS, Kerberos is already installed.

## Installation
> [!NOTE]
> The initial installation will be slow on Windows/Linux. This is normal as the Python Kerberos libraries must be compiled [due to technical reasons](https://github.com/jborean93/pykrb5/issues/9#issuecomment-998203020). Subsequent updates will be much faster, especially with `uv`.


[uv](https://docs.astral.sh/uv/getting-started/installation/) is the recommend way to install Devious-WinRM.

`uv tool install devious-winrm`

Alternatively, use pipx or pip:

`pipx install devious-winrm`

`pip install devious-winrm`

Sample usage:
```ps1
dwrm ws01.example.com -u 1upbyte -p supersecret123 -k --dc dc01.example.com
```