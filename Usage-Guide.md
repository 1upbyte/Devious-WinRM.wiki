## Launching
```ps1
[+] Devious-WinRM v1.2.0 by 1upbyte
                                                                                                                            
 Usage: dwrm [OPTIONS] HOST                                                                                                 
                                                                                                                            
 Parse command line arguments and forward them to the terminal.                                                             
                                                                                                                            
                                                                                                                            
╭─ Arguments ──────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ *    host      TEXT  [default: None] [required]                                                                          │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ Options ────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ --username                -u      TEXT     Username used for authentication. [default: None]                             │
│ --password                -p      TEXT     Password used for authentication. Cannot be used with an NTLM hash.           │
│                                            [default: None]                                                               │
│ --port                    -P      INTEGER  Port of remote host, 5985 by default, 5986 when using SSL. [default: 5985]    │
│ --kerberos                -k               Kerberos authentication. If no username is provided, uses cached TGT.         │
│                                            Requires specifiying a domain controller.                                     │
│ --hash                    -H      TEXT     NTLM Hash. Accepts both LM:NTLM or just NTLM. Cannot be used with password.   │
│                                            [default: None]                                                               │
│ --domain-controller,--dc          TEXT     FQDN for the domain controller. Required for Kerberos authentication.         │
│                                            [default: None]                                                               │
│ --install-completion                       Install completion for the current shell.                                     │
│ --show-completion                          Show completion for the current shell, to copy it or customize the            │
│                                            installation.                                                                 │
│ --help                    -h               Show this message and exit.                                                   │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```
## Commands
### `help`
Show help information
```ps1
[+] Available commands:
[+] exit: Exit the application.
[+] help: Show help information.
[+] upload: Upload a file. Use --help for usage.
[+] download: Download a file. Use --help for usage.
[+] invoke: Invoke a .NET binary in memory. Use --help for usage.
[+] bypass_amsi: Bypass the Antimalware Scan Interface (AMSI).
[+] localexec: Run a command with a local token. Use --help for usage.
```

***

### `upload`
Upload a file, either to a file or to a Powershell variable. The latter is useful for OpSec. 

The file will be uploaded as a ByteArray, meaning text will have to be decoded using `[System.Text.Encoding]::UTF8.GetBytes($variable)`.

The file will be transfer in chunks, so there is no maximum file size. However, uploading via Powershell has additional overhead when compared to HTTP or SMB, impacting speeds and (possibly) reliability.

The upload function also overrides the default maximum size for Powershell pipeline packets. This results in faster uploads.
```ps1
usage: upload [-h] [-o] local_path [destination]

positional arguments:
  local_path
  destination      prepend with a $ to store the file in a variable instead of on disk

options:
  -h, --help       show this help message and exit
  -o, --overwrite  overwrite the existing file if it exists (Default: False).

Large files may struggle to transfer.
```

***

### `download`
Download a file. Transfers will be slower than uploads as the maximum pipeline packet size cannot be overridden when downloading.

The file will be transfer in chunks, so there is no maximum file size. However, uploading via Powershell has additional overhead when compared to HTTP or SMB, impacting speeds and (possibly) reliability.
```ps1
usage: download [-h] [-o] remote_path [local_path]

positional arguments:
  remote_path
  local_path

options:
  -h, --help       show this help message and exit
  -o, --overwrite  overwrite the existing file if it exists (Default: False).

Large files may struggle to transfer.
```

***

### `invoke`
Execute a .NET binary in memory. Useful for AV bypass and general OpSec. 

The binary will be uploaded to a Powershell variable named with the first 7 characters of the SHA256 hash. Executing the same binary will then use the cached version.
```ps1
usage: invoke [-h] [-c] local_path ...

positional arguments:
  local_path
  args            arguments to pass to the binary.

options:
  -h, --help      show this help message and exit
  -c, --no_cache  re-upload the binary instead of using the cached copy (Default: False).

Large files may have issues uploading.
```

***

### `bypass_amsi`
Attempts to bypass the Antimalware Scan Interface (AMSI) and patch Event Tracing for Windows (ETW). This uses the same scripts that [Evil-WinRM uses](https://github.com/Hackplayers/evil-winrm/blob/ffe958c841da655ba3c44740ca22aa0eee9fc5ed/evil-winrm.rb#L1059). All credit to the Evil-WinRM team.

Oftentimes the bypass is not necessary and using `invoke` will do enough to evade Windows Defender.

***

### `localexec`
Run a command with a local logon token. This is useful for commands such as 'Get-Service' which traditionally do not work via WinRM due using a network logon. 

Under the hood, this command uses [RunasCs](https://github.com/antonioCoco/RunasCs) with a logon type of 9.
``ps1
usage: localexec [-h] [-t TIMEOUT] [-n] ...

Run a command with a local token. This is useful for commands such as 'Get-Service' which usually do not work via WinRM.
Uses RunasCs from github/antonioCoco under the hood.

positional arguments:
  command               the command to run. Does not need quotes even with arguments and spaces.

options:
  -h, --help            show this help message and exit
  -t, --timeout TIMEOUT
                        the waiting time (in ms)for the created process. This will halt RunasCs until the spawned process
                        ends and sent the output back to the caller. If you set 0 no output will be retrieved and a
                        background process will be created. Default: 120000 (2 minutes).
  -n, --no-powershell   prevent commands from being wrapped with 'powershell -c <command>'.
```