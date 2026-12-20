Windows Server Health Checks and Troubleshooting

Project: 01 – Windows Server Health Monitoring
Category: Windows Server Administration
Status: Documentation prepared; hands-on validation pending
Environment: Windows Server (reference procedure)

1. Objective

Establish a routine server health-check procedure to identify performance issues, service failures, storage constraints and network connectivity problems.

The objective is to understand how a System Administrator monitors server availability and investigates common operational issues.

2. Scope

This procedure covers:

- CPU utilisation
- Memory utilisation
- Disk capacity
- Windows service availability
- Windows Event Viewer
- Network connectivity
- Basic troubleshooting and escalation

3. Tools Used

Tool| Purpose
Task Manager| CPU, memory and process monitoring
Resource Monitor| Detailed resource analysis
Performance Monitor| Performance counters and trends
Event Viewer| System and application error analysis
PowerShell| Server health checks and administration
Services Console| Windows service management
Command Prompt| Basic network diagnostics

4. CPU Utilisation Check

Purpose: Identify unusually high processor utilisation and resource-intensive processes.

GUI procedure

1. Open Task Manager.
2. Select the Performance tab.
3. Select CPU.
4. Review utilisation and processor activity.
5. Open the Processes tab to identify resource-intensive applications.

PowerShell commands

Display processor information:

Get-CimInstance Win32_Processor |
Select-Object Name, NumberOfCores, NumberOfLogicalProcessors

Identify processes consuming CPU time:

Get-Process |
Sort-Object CPU -Descending |
Select-Object -First 10 Name, Id, CPU
<img width="1527" height="860" alt="2364f7812c965f769d7900079e2251986306a7bbbe57f38c2eabb7e7a022822b" src="https://github.com/user-attachments/assets/ec716b18-3a67-4866-8576-a9a0cf345745" />



Troubleshooting considerations:

- Identify processes consuming excessive resources.
- Check whether scheduled tasks or applications are running.
- Review application and system event logs.
- Compare utilisation against normal operating baselines.
- Escalate persistent application-related issues to the appropriate team.

5. Memory Utilisation Check

Purpose: Identify memory pressure and potential resource exhaustion.

GUI procedure

1. Open Task Manager.
2. Select Performance.
3. Select Memory.
4. Review memory usage, available memory and committed memory.

PowerShell commands

Get-CimInstance Win32_OperatingSystem |
Select-Object `
@{Name="TotalMemoryGB";Expression={[math]::Round($_.TotalVisibleMemorySize/1MB,2)}},
@{Name="FreeMemoryGB";Expression={[math]::Round($_.FreePhysicalMemory/1MB,2)}}

Troubleshooting considerations:

- Identify processes with high memory consumption.
- Check for unexpected application behaviour.
- Review memory trends rather than relying on a single reading.
- Investigate possible memory leaks.
- Coordinate application or service restarts through change procedures.

6. Disk Space and Storage Check

Purpose: Monitor available storage and prevent disk-capacity-related service interruptions.

GUI procedure

1. Open File Explorer.
2. Navigate to This PC.
3. Review available space on server drives.
4. Identify volumes approaching capacity.

PowerShell commands

Get-Volume |
Select-Object DriveLetter, FileSystemLabel, FileSystem,
@{Name="SizeGB";Expression={[math]::Round($_.Size/1GB,2)}},
@{Name="FreeGB";Expression={[math]::Round($_.SizeRemaining/1GB,2)}}

Identify disks:

Get-Disk

Troubleshooting considerations:

- Identify large log files and temporary files.
- Review application and backup storage consumption.
- Check for failed or incomplete backup jobs.
- Verify disk health and storage alerts.
- Follow retention policies before deleting files.

Never delete system files or application data without approval.

7. Windows Services Monitoring

Purpose: Verify that essential Windows services are operating correctly.

GUI procedure

1. Press "Win + R".
2. Enter "services.msc".
3. Review service status.
4. Identify stopped or unexpectedly disabled services.
5. Investigate dependencies and related application errors.

PowerShell commands

List running services:

Get-Service |
Where-Object {$_.Status -eq "Running"}

Identify stopped services:

Get-Service |
Where-Object {$_.Status -eq "Stopped"}

Check a specific service:

Get-Service -Name Spooler

Troubleshooting considerations:

- Verify whether the service is expected to run.
- Check service dependencies.
- Review the service startup type.
- Investigate related Event Viewer entries.
- Restart services only after assessing business impact and obtaining required approval.

8. Event Viewer Analysis

Purpose: Investigate system errors, application failures and unexpected service interruptions.

GUI procedure

1. Open Run.
2. Enter "eventvwr.msc".
3. Navigate to Windows Logs.
4. Review:
   - Application
   - Security
   - Setup
   - System
5. Filter events by Critical, Error and Warning.
6. Review event timestamps, Event IDs and descriptions.

PowerShell command

Retrieve recent system errors:

Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    Level = 2
} -MaxEvents 20 |
Select-Object TimeCreated, Id, ProviderName, Message

Troubleshooting considerations:

- Correlate event timestamps with reported incidents.
- Identify recurring errors.
- Check whether multiple events share a common cause.
- Review associated service or driver failures.
- Document findings before escalating.

9. Network Connectivity Checks

Purpose: Identify network connectivity and name-resolution issues affecting server availability.

Commands

Check IP configuration:

ipconfig /all

Test connectivity to a gateway:

ping <gateway-ip>

Test DNS name resolution:

nslookup <hostname>

Test a specific server port using PowerShell:

Test-NetConnection <server-name> -Port 443

Troubleshooting considerations:

- Verify IP address, subnet mask and default gateway.
- Check DNS server configuration.
- Investigate packet loss and latency.
- Verify firewall rules and required ports.
- Escalate suspected routing or infrastructure issues.

10. Routine Server Health Checklist

Check| Expected condition
CPU| Within established baseline
Memory| Sufficient available memory
Disk| Adequate free capacity
Services| Required services running
Event Viewer| No unresolved critical errors
Network| Required connectivity available
Backups| Latest scheduled backup successful
Monitoring| No unresolved high-priority alerts

Note: Acceptable thresholds depend on workload, server role and organisational monitoring policies.

11. Sample Troubleshooting Scenario

Scenario: A server is reported as slow by application users.

Symptoms:

- Users experience delayed application responses.
- Server performance alerts are reported.
- Application responsiveness is inconsistent.

Investigation procedure:

1. Check CPU utilisation in Task Manager.
2. Review memory consumption.
3. Check available disk space.
4. Review running processes.
5. Inspect System and Application event logs.
6. Verify network connectivity.
7. Identify whether the issue is isolated to one application or affects the entire server.

Possible causes:

- High CPU utilisation.
- Memory pressure.
- Insufficient disk capacity.
- Failed or unresponsive services.
- Network latency.
- Application-side performance problems.

Resolution approach:

Determine the root cause using collected evidence. Apply the approved corrective action, validate service availability and monitor the server for recurrence.

This is a simulated troubleshooting scenario, not a record of a completed production incident.

12. Security and Operational Considerations

- Use authorised administrative accounts.
- Follow least-privilege access principles.
- Do not expose RDP or management ports unnecessarily.
- Follow change-management procedures.
- Protect logs and sensitive system information.
- Obtain approval before restarting critical services.
- Maintain appropriate backup and recovery procedures.

13. Evidence and Validation

The following evidence will be added after practical execution:

- [ ] Task Manager CPU and memory screenshots
- [ ] Disk utilisation output
- [ ] Windows Services status screenshot
- [ ] Event Viewer error investigation
- [ ] PowerShell health-check output
- [ ] Network connectivity test results

Reference screenshots must be labelled as reference material, not personal execution evidence.

14. Learning Outcomes

After completing this exercise, the learner should be able to:

- Perform basic Windows Server health checks.
- Identify CPU, memory and disk resource issues.
- Inspect Windows services.
- Investigate system and application events.
- Perform basic network diagnostics.
- Follow a structured troubleshooting process.

15. References

- Microsoft Learn: https://learn.microsoft.com/en-us/windows-server/
- Windows PowerShell documentation: https://learn.microsoft.com/en-us/powershell/
- Windows Performance Monitor: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/perfmon

---

Portfolio: Server Watchtower
Author: Sidaray Khilare
Focus: IT Support | Windows Server Administration | Infrastructure Operations
