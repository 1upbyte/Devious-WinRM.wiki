### Server not found in Kerberos database
When using Kerberos on a HackTheBox machine, this error occurs on login:
`SpnegoError (4294967295): Major (851968): Unspecified GSS failure.  Minor code may provide more information, Minor (2529638919): Server not found in Kerberos database, Context: Processing security token`
A common issue is that in the hosts file, the domain controller's FQDN needs to be first. Ex:
```txt
# Bad
10.10.10.10 1upbyte.htb dc.1upbyte.htb

# Good
10.10.10.10 dc.1upbyte.htb 1upbyte.htb
```
***
