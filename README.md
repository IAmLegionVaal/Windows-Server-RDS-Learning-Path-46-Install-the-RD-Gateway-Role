# Windows Server RDS Learning Path 46 — Install the RD Gateway Role

**Level:** Advanced · **Module:** 46/70

## Goal
Install RD Gateway and add it to the RDS deployment without exposing the Session Host directly.

## Prerequisites
- Healthy RDS deployment
- Gateway FQDN and certificate plan
- Simulated external client network

## Setup
1. Add the Gateway server to Server Manager.
2. In RDS Overview select **+ RD Gateway**.
3. Select the target server and enter the external FQDN used by clients.
4. Install required IIS and NPS dependencies.
5. Verify RD Gateway Manager, services and event logs.
6. Keep external publishing disabled until certificate and authorization policies are complete.

```powershell
Get-WindowsFeature RDS-Gateway,NPAS,Web-Server
Get-Service TSGateway,IAS,W3SVC
Get-RDDeploymentGatewayConfiguration -ConnectionBroker 'RDS01.corp.lab'
Get-WinEvent -LogName 'Microsoft-Windows-TerminalServices-Gateway/Operational' `
 -MaxEvents 50 -ErrorAction SilentlyContinue
```

## Evidence
Store role installation, services, deployment Gateway settings, FQDN and event logs under `evidence/`.

## Troubleshooting
If Gateway cannot be added, verify domain trust, DNS, Server Manager connectivity and pending restarts.

## Security
Do not forward TCP 3389 from the Internet. RD Gateway should provide the HTTPS entry path.

## Rollback
Remove Gateway from the deployment before uninstalling the role.

## Next
`Windows-Server-RDS-Learning-Path-47-Configure-an-RD-Gateway-Certificate`
