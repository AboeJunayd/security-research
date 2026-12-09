# Microsoft Defender Antivirus Hardening — Local Exclusion Control

A proof of concept (PoC) evaluating whether centrally managed antivirus exclusions can be enforced while preserving local administrator privileges.

## 1. Background

In the tested configuration, users with local administrator privileges could independently configure Microsoft Defender Antivirus exclusions. This allows files or directories to be excluded from regular antivirus scanning and increases the risk of malware going undetected or security settings being changed without approval.

The objective of this research was to determine whether local exclusions could be made ineffective without removing the administrator privileges required by developers.

## 2. Recommended security control

Disable local administrator merge through centrally managed Group Policy (`DisableLocalAdminMerge = 1`). This prevents locally configured exclusions from being merged into the effective configuration while allowing centrally approved exclusions to remain effective.

## 3. Lab environment and scope

All tests were performed in a controlled personal lab using an Active Directory domain controller, a domain-joined Windows 11 Pro workstation and a dedicated domain test account with local administrator privileges. No company data or malware was used. Hostnames and account identifiers are omitted from this public version. The screenshots are selected original lab evidence; identifying screenshots are omitted.

## 4. Baseline: reproducing the security gap

The test account was verified using `whoami` and `whoami /groups`. The local Administrators group (SID `S-1-5-32-544`) was enabled in the access token, and the session had High integrity.

A harmless text file was created at `C:\DefenderLab\test.txt` and added as a file exclusion through Windows Security > Virus & threat protection settings > Exclusions. The exclusion was visible in the interface and in the following command output:

```powershell
Get-MpPreference | Select-Object -ExpandProperty ExclusionPath
```
<img width="1551" height="972" alt="image" src="https://github.com/user-attachments/assets/0cdd3aea-fdc2-4928-ac83-3d7e562832e4" />



To distinguish a configured exclusion from an effective one, the Defender command-line utility was used:

```powershell
& "$env:ProgramFiles\Windows Defender\MpCmdRun.exe" `
    -CheckExclusion -Path "C:\DefenderLab\test.txt"
```

<img width="1927" height="324" alt="image" src="https://github.com/user-attachments/assets/a316bda2-7d6b-4457-a494-bd9d8de96eea" />


Defender reported `is excluded` (exit code 0). This reproduced the security gap in the lab. It does not imply that all Defender or EDR capabilities were disabled.

## 5. Implementation through Group Policy

Before deployment, inventory existing exclusions, identify legitimate requirements and check for conflicting GPO or MDM settings. Start with a dedicated pilot OU containing the target computer objects.

1. Open Group Policy Management (`gpmc.msc`).
2. Create and link a GPO to the pilot OU, for example `SEC - Defender - Disable Local Admin Merge`.
3. Edit the GPO and navigate to:

   `Computer Configuration > Policies > Administrative Templates > Windows Components > Microsoft Defender Antivirus`

4. Open **Configure local administrator merge behavior for lists**.
5. Set the policy to **Enabled**, then select **Apply** and **OK**. Enabled means local merging is disabled for this setting.
6. Confirm the GPO link and security filtering apply to the target computers.
7. Refresh and verify computer policy from an elevated PowerShell session:

```powershell
gpupdate /target:computer /force
gpresult /scope computer /r
reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows Defender" /v DisableLocalAdminMerge
```

Expected registry value: `REG_DWORD 0x1`. The lab also confirmed the setting was Enabled in the Group Policy results report. For a detailed report, use `gpresult /h C:\DefenderLab\gpresult.html /f` (the directory must exist).

## 6. Validation

### 6.1 Existing local exclusion

After applying the policy, the original test file was checked again using `MpCmdRun.exe -CheckExclusion`. Defender returned `is not excluded` (exit code 1).

<img width="1921" height="164" alt="image" src="https://github.com/user-attachments/assets/b274a1ff-30a8-4b15-8371-1bb1734d58c7" />


### 6.2 Windows Security interface

The option to add an exclusion was disabled. Windows Security displayed a message stating that changing exclusions had been disabled by the administrator.

<img width="1592" height="1251" alt="image" src="https://github.com/user-attachments/assets/1ba5c5de-c667-436c-8d79-1dc2049a2812" />


### 6.3 PowerShell validation

A local exclusion was attempted through PowerShell. Although the command returned no error, `Get-MpPreference` did not list the path and `MpCmdRun.exe` confirmed it was not excluded. A successful-looking command is not sufficient evidence that the effective security configuration changed.

<img width="1909" height="371" alt="image" src="https://github.com/user-attachments/assets/1527f284-dfa3-4f4a-8420-f51dfaf1f161" />


### 6.4 Registry and logging

A local registry entry for the test path was still visible during the investigation. This alone does not establish an effective exclusion.

<img width="1069" height="165" alt="image" src="https://github.com/user-attachments/assets/2016012b-4ea7-416c-ab31-8f3632ce5a50" />


Defender Operational event ID 5007 recorded the original exclusion and the policy change from 0 to 1. Direct registry manipulation was not fully tested. Registry telemetry should therefore be interpreted alongside effective configuration checks, rather than treated as proof that antivirus scanning was bypassed.

### 6.5 Centrally managed exclusions

A second harmless file, `C:\DefenderLab\central-test.txt`, was used to verify that centrally approved exclusions remained functional.

Within the same GPO, navigate to **Microsoft Defender Antivirus > Exclusions > Path Exclusions**. Set it to Enabled, select Show, enter the approved test path as the value name with value `0`, and save using OK and Apply. Refresh computer policy.

In production, use only explicitly approved paths; the lab paths are examples, not deployment recommendations.

Check both paths using the Defender command-line utility as shown in section 4. The local test file returned `is not excluded` (1), while the centrally managed test file returned `is excluded` (0).

<img width="1886" height="356" alt="image" src="https://github.com/user-attachments/assets/c685a0be-7877-44b8-bd8f-d33974543499" />


### 6.6 Persistence after reboot

After restarting the workstation, the policy value and both effective exclusion states remained unchanged. Defender health was verified using:

```powershell
Get-MpComputerStatus | Select-Object AMRunningMode, `
    AntivirusEnabled, RealTimeProtectionEnabled, IsTamperProtected
```

<img width="1894" height="912" alt="image" src="https://github.com/user-attachments/assets/2f476dbf-ce9c-4cfa-acf3-5d5795e15a9c" />


Defender was in Normal mode, with antivirus, real-time protection and tamper protection enabled.

### 6.7 Local administrator privileges

The test account retained its enabled Administrators group and High integrity token after reboot. To validate a functional administrative operation, a temporary local group was created, queried and removed:

```powershell
New-LocalGroup -Name "Lab-AdminValidation"
Get-LocalGroup -Name "Lab-AdminValidation"
Remove-LocalGroup -Name "Lab-AdminValidation"
```

<img width="1147" height="545" alt="image" src="https://github.com/user-attachments/assets/1a32858d-afc8-40b6-82de-5c92e46b1c68" />


The operation succeeded. This demonstrates that the tested administrative capability was retained, not that every developer workload will remain unaffected.

## 7. Test results

| ID | Test | Result |
| --- | --- | --- |
| AV-001 | Baseline local exclusion effective | Pass |
| AV-002 | Group Policy applied | Pass |
| AV-003 | Existing local exclusion no longer effective | Pass |
| AV-004 | GUI modification restricted | Pass |
| AV-005 | PowerShell attempt does not produce effective exclusion | Pass |
| AV-006 | Central exclusion effective | Pass |
| AV-007 | Persistence after reboot | Pass |
| AV-008 | Local administrator capability retained | Pass |

## 8. Conclusion and limitations

The PoC demonstrated that disabling local administrator merge through Group Policy prevented locally configured antivirus exclusions from becoming effective through the tested methods. Centrally managed exclusions and local administrator privileges were retained, including after a reboot.

This is a targeted hardening measure, not a complete security boundary against a privileged attacker. Direct registry manipulation was not fully validated, representative developer workloads were not tested, and no malware detection experiment was performed. The results apply to the tested lab configuration.

## 9. Deployment considerations and rollback

Start with a limited pilot, inventory necessary exclusions, validate representative developer workflows and monitor performance and security telemetry. Expand the deployment only after reviewing the pilot results.

Record the original policy configuration before making changes. If rollback is necessary, restore the previous settings, refresh computer policy and verify effective exclusions again. Previously configured local exclusions may become effective again after rollback. Remove temporary lab exclusions and test files after completing validation.
