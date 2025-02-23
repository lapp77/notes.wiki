# WSL Networking
Source: https://learn.microsoft.com/en-us/windows/wsl/networking

### Add inbound rule in Windows Defender Firewall
Setup HyperV Firewall Rule:
```
Get-NetFirewallHyperVVMCreator
Get-NetFirewallHyperVVMSetting -PolicyStore ActiveStore -Name '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}'
Set-NetFirewallHyperVVMSetting -Name '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' -DefaultInboundAction Allow
Get-NetFirewallHyperVRule -VMCreatorId '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}'
New-NetFirewallHyperVRule -Name Postgres-Allow-Inbound -DisplayName "Postgres Default Allow Rule" -Direction Inbound -VMCreatorId '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' -Protocol TCP -LocalPorts 5432
```

### Allow remote connection to service running inside WSL in NAT mode
```
# connectaddress=(wsl hostname -I)
netsh interface portproxy add v4tov4 listenport=5432 listenaddress=0.0.0.0 connectport=5432 connectaddress=172.20.125.115
```
