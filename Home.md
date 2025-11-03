RQS VPN Troubleshooting & Readiness – Wiki

Welcome! This wiki explains the end-to-end flow of the VPN Troubleshooting toolkit (v7.3.2b), how data moves between Intune/Graph, Azure VPN Gateway, Azure Monitor/Log Analytics, and optional client telemetry via Azure Monitor Agent (AMA) + Data Collection Rules (DCRs). It also covers workspace setup and operations.

How the Script Works (v7.3.2b)
⦁	Graph: managedDevices, configuration states, certificate states (displayName match; resolves displayName by ID when CertPolicyId provided).
⦁	Azure: gateway snapshot + live P2S sessions; diagnostics enablement.
⦁	LAW: probes for AzureDiagnostics; runs history KQL when present.
⦁	RasClient: probes for Event/WindowsEvent; parses 20227 and classifies.
⦁	Outputs: Readiness, Sessions, GatewayConfig CSVs.

Security & Permissions
⦁	Graph scopes: DeviceManagementManagedDevices.Read.All, DeviceManagementConfiguration.Read.All, Directory.Read.All, GroupMember.Read.All, Device.Read.All.
⦁	RBAC: read on VPN Gateway + LAW (Log Analytics Reader).
⦁	Data handling: CSVs may contain UPNs, IPs, and error text.

# Set up the Log Analytics Workspace (LAW)

1. Create or reuse a LAW (e.g., `MonitorVPN`).
2. Enable VPN Gateway diagnostics to LAW (IKEDiagnosticLog, P2SDiagnosticLog).
3. Verify data with a probe in Logs:
  kusto
   AzureDiagnostics
   | where TimeGenerated > ago(1h)
   | where Category in ('P2SDiagnosticLog','IKEDiagnosticLog')
   | take 1

4. (Optional) Plan AMA + DCR for client RasClient telemetry.

# Troubleshooting

## No history yet
- Wait 5–15 minutes after enabling diagnostics.
- Probe:
kusto
AzureDiagnostics
| where TimeGenerated > ago(1h)
| where Category in ('P2SDiagnosticLog','IKEDiagnosticLog')
| take 1


## No RasClient data
- Ensure AMA installed; DCR associated.
- Probe:
kusto
.show tables | where TableName in ('Event','WindowsEvent')


# Architecture & Data Flow


This solution correlates live P2S sessions, Intune policy/device signals, and historical P2S outcomes, with optional client-side RasClient errors.

 Intune/Graph      Azure VPN Gateway          Log Analytics (LAW)           Optional Client Signal
  ┌──────────┐     ┌────────────────┐        ┌──────────────────────┐       ┌─────────────────────┐
  │Managed   │     │ vng-eus2-hub   │        │  AzureDiagnostics     │       │ AMA + DCR          │
  │Devices   ├────▶│ Live P2S       ├──┐     │  (IKEDiagnosticLog,   │       │ (Event/WindowsEvent│
  │Policies  │     │ Sessions API   │  │     │   P2SDiagnosticLog)   │       │  RasClient 20227)  │
  └────┬─────┘     └────────────────┘  │     └─────────┬─────────────┘       └─────────┬──────────┘
       │ Graph: device states, certs   │               │ KQL                          │ KQL
       ▼                               ▼               ▼                              ▼
    Script (7.3.2b)  ────────────────────────────────────────────────────────────────────────────────
       │  • Graph (managedDevices, policy state, cert states)
       │  • Live sessions from VPN gateway
       │  • Probes LAW (AzureDiagnostics) for history
       │  • (Optional) RasClient 20227 from Event/WindowsEvent
       ▼
   CSV Reports: Readiness + Sessions + Gateway snapshot

# Client Telemetry: AMA & DCR for RasClient

## Portal Steps
1. Monitor → Data Collection Rules → + Create
2. Name: `dcr-rasclient-20227`, region = LAW region
3. Data sources → Windows Event Logs
   - Log name: `System`
   - XPath:
  xml
   <QueryList>
     <Query Id="0" Path="System">
       <Select Path="System">*[System[Provider[@Name='RasClient'] and (EventID=20227)]]</Select>
     </Query>
   </QueryList>
 
   - Destination: your LAW
4. Associate to Windows clients (Windows client AMA association) or to VMs/Arc

## Intune AMA Deployment

msiexec /i AzureMonitorAgentClientSetup.msi /qn /norestart


## Validation

.show tables | where TableName in ('Event','WindowsEvent')

FAQ
Why no history? Pipeline warm-up; verify AzureDiagnostics probe.
Do laptops need Arc? No; use AMA client installer + DCR association.
Where do RasClient events land? Event/WindowsEvent tables in LAW.

