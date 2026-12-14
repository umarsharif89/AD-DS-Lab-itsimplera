# Commands and Shortcuts Used

## Network checks (server and client)

```
hostname
ipconfig /all
ping 192.168.175.20
ping 192.168.175.10
nslookup itsimplera.local
ping itsimplera.local
ipconfig /flushdns
```

`Win + R`, then `ncpa.cpl` opens network adapter settings.

## Install the AD DS role (PowerShell)

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

## Verify the Domain Controller (after reboot)

```
dcdiag /q
net share
```

Expected shares: `SYSVOL` and `NETLOGON`.

## Management consoles (Win + R)

| Command | Tool |
|---|---|
| `servermanager` | Server Manager |
| `dsa.msc` | Active Directory Users and Computers |
| `dsac.exe` | Active Directory Administrative Center |
| `dnsmgmt.msc` | DNS Manager |
| `sysdm.cpl` | Computer Name / domain join |

## Verify on the domain-joined client

```
whoami
hostname
echo %logonserver%
systeminfo | findstr /B /C:"Domain"
```

## Troubleshooting: missing reverse lookup zone

In DNS Manager on SRV-01:

1. Reverse Lookup Zones > New Zone > Primary, AD-integrated
2. Network ID `192.168.175`, which creates `175.168.192.in-addr.arpa`
3. Add or update the PTR record for SRV-01 (192.168.175.10)

Then on the client:

```
ipconfig /flushdns
nslookup itsimplera.local
```
