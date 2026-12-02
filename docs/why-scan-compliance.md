# Why MECM's update compliance can't be trusted

MECM's software update compliance comes from the Windows Update Agent (WUA) on each device. WUA scans against the WSUS catalog and decides, update by update, whether it is **Required** or **Not required**. A device with no Required updates in a deployment is **compliant**.

That answer is often wrong. Many devices that are months or years behind report as fully compliant because none of today's updates apply to them due to the applicability criteria Microsoft adds to updates. If a device falls far enough behind, it can't apply the latest updates. Nothing fails, nothing is reported missing, and the dashboards stay green. It's even worse than that: most of the reports treat a Not required result as a compliant system.

This page lists the reasons, and the hidden minimum patch levels in Microsoft's own updates.

## How "Not required" becomes "compliant"

1. WUA checks each update's rules on the device. If any rule is false, the update is **Not required**.
2. The device reports each update that is Required or Installed, and when it scanned. MECM stores no row for an update that is Not required. It works out Not required later: the device scanned after the update arrived, and didn't report it. No reason is sent or stored.
3. MECM's evaluation of the results is not product aware; that is, it doesn't realize that there's a problem when the latest Windows 11 24H2 update evaluates as Not required on a Windows 11 24H2 system. All it sees is the metadata and the scan results, and they say Not required.
4. Deployments, software update groups, compliance reports and dashboards count Not required as **compliant**. See [How the console and reports count compliance](#how-the-console-and-reports-count-compliance).
5. Nothing says the device is behind. The update title, the KB article, the MECM console and Microsoft's online documentation don't show the rules.

## Reasons an update is "Not required" on a device that needs it

| Reason | What happens | How to spot it |
| --- | --- | --- |
| **The OS's product isn't synced** | The product (for example *Windows 11*) isn't selected on the software update point. Its updates never reach the catalog, so nothing applies. | Devices on an OS with no updates in the catalog. Steep shows **Product not enabled in SUP**. |
| **A classification isn't synced** | The same, for one kind of update. Enablement packages are in the **Upgrades** classification, which many sites don't sync. | Updates you expect never appear in the catalog. |
| **A minimum patch level isn't met** | Newer cumulative updates only apply on top of a minimum build. If the device is below that minimum build, newer updates evaluate as Not required. | The build revision is below the [minimum in the table](#hidden-minimum-patch-levels). |
| **The servicing stack is too old** | Some cumulative updates need a minimum servicing stack version. Without it, they are Not required. This mostly affects older Operating Systems from before Microsoft started including Servicing Stack Updates inside the Latest Cumulative Update. | The servicing stack version is below the [minimum in the table](#hidden-minimum-patch-levels). |
| **No ESU licence, or last year's** | Windows 10 22H2 updates after October 2025, and Windows 10 Enterprise LTSB 2016 updates from November 2026, apply only with an Extended Security Updates licence. From November 2026, a Windows 10 22H2 **Year 1** licence no longer counts. | Windows 10 devices with nothing Required, on an old build revision. |
| **The edition is out of support** | Home and Pro lose support months before Enterprise and Education. From the next month, the release's updates apply only to the editions still supported. A Windows 11 24H2 Pro device finds the November 2026 update Not required. | The edition (`EditionID`) compared to the release's end-of-support date for that edition. See [Edition and channel checks](#edition-and-channel-checks). |
| **The channel is out of support** | Some releases have a General Availability (GA) channel and a Long-Term Servicing Channel (LTSC) on the same build. The GA channel ends years before LTSC. From then on, the updates apply only to LTSC editions. A Windows 10 21H2 Enterprise device cannot install the patches that LTSC 2021 installs even though they are both build **19044**. | The edition: LTSC editions end in `S` (`EnterpriseS`, `IoTEnterpriseS`). |
| **The release is out of support** | No new update is released for it, so nothing is ever Required again. | The release compared to Microsoft's end-of-support dates. |
| **The enablement package is missing** | Windows 10 2004, 20H2, 21H1, 21H2 and 22H2 share one code base. A small enablement package moves a device to the next release. Without it, the device stays on an out-of-support release. The enablement packages have their own minimum patch levels. | Build 19041, 19042, 19043, or 19044 on an edition that isn't LTSC. |
| **Windows Update for Business policies conflict** | Windows Server 2025 cumulative updates are Not required when the device honours Windows Update for Business deferrals. A device with both WSUS and deferral policies can see them as Not required. | Deferral policies (Group Policy or MDM) on WSUS-managed Server 2025 devices. |

### The same build can be two different things

Windows 10 21H2 and Windows 10 Enterprise LTSC 2021 are both build **19044**. LTSC 2021 still gets monthly updates. Windows 10 21H2 Enterprise and Education stopped getting them in June 2024.

A 19044 device can look like LTSC 2021 while it is a 21H2 device that never got the 22H2 enablement package. It reports compliant, and it's years behind. Only the edition tells them apart: LTSC is `EnterpriseS`.

The same is true of Windows 11 24H2 and Windows 11 Enterprise LTSC 2024: both are build **26100**. If you have an ADR that deploys just 24H2 updates, don't delete it after your 24H2 devices are updated to 25H2 or 26H2 if you still have LTSC 2024 devices to patch!

### Edition and channel checks

When an edition or channel loses support, the release's later updates check the edition. Every other edition finds them Not required.

| Release | Later updates apply only to | First seen |
| --- | --- | --- |
| Windows 11 24H2 | Enterprise, Education, IoT Enterprise, LTSC, Enterprise multi-session | November 2026 |
| Windows 11 23H2 | Enterprise, Education, IoT Enterprise, Enterprise multi-session | December 2025 |
| Windows 11 22H2 | Enterprise, Education, IoT Enterprise, Enterprise multi-session | November 2024, until October 2025 |
| Windows 11 21H2 | Enterprise, Education, IoT Enterprise | November 2023, until October 2024 |
| Windows 10 22H2 | Editions with an ESU licence | November 2025 |
| Windows 10 21H2 | Enterprise, Education, LTSC, IoT Enterprise | October 2023 |
| Windows 10 21H2 | LTSC only | 2025 updates onwards |
| Windows 10 20H2 | Enterprise, Education, LTSC, IoT Enterprise | August 2022, until May 2023 |
| Windows 10 1809 | Enterprise, Education, LTSC, Windows Server 2019 | January 2021 |
| Windows 10 1809 | LTSC, Windows Server 2019 | June 2021 |
| Windows 10 1607 | LTSB, Windows Server 2016 | 2019 updates onwards |

Each check starts soon after that edition or channel reaches end of support. Windows 11 24H2 Home and Pro reached it in October 2026. Every 24H2 Home and Pro device in your estate now reports compliant for every new update.

"First seen" is the earliest update we could check, so some started earlier.

### Other reasons compliance looks better than it is

These don't make an update Not required, but they hide devices that are behind:

- **Old scans keep old answers.** Compliance is the last successful scan. A device with a broken WUA that hasn't scanned for months keeps its old state or shows Unknown.
- **Each screen and report in MECM counts differently.** Some count Unknown devices against you, some leave out devices that haven't been online lately. See the next section.
- **A failing software update point stops scans.** If the WSUS website (WsusPool in IIS) or the WSUS database is failing, scans fail. Devices keep the answers from their last good scan, and every update since shows Unknown.
- **A scan with errors counts as a clean scan.** MECM records two scan results as complete: *Scan completed* and *Scan completed with errors*. After either, every update the device didn't report as Required or Installed becomes Not required. An update the scan couldn't evaluate counts as compliant.
- **Devices without a working client aren't counted at all.**
- **A catalog that's behind can't show new updates.** If the software update point hasn't synced, the newest updates can't be Required. A child SUP that has stopped syncing because of DB health or connectivity issues impacts all of the devices that rely on it for scan results.
- **Compliance is per deployment.** A device is compliant with a software update group even if it needs an update that isn't in the group.

## How the console and reports count compliance

Every MECM screen and report puts each device in one of four states for an update:

| State | Meaning |
| --- | --- |
| **Installed** | The device reported it installed. |
| **Required** | The device reported it needs it. |
| **Not required** | The device scanned after the update arrived and didn't report it. |
| **Unknown** | The device hasn't scanned since the update arrived, or never scanned. |

They all count **Not required as compliant**. They differ in what they divide by:

| Where | Compliant | Out of | Unknown devices |
| --- | --- | --- | --- |
| Console: **All Software Updates**, *Percent Compliant* | Installed + Not required | Every client in the site | Count against you |
| Console: **Software Update Groups**, *Percent Compliant* | Installed + Not required, for the group | Every client in the site | Count against you |
| Report: **Compliance 1 - Overall compliance** | Installed + Not required | Every client in the chosen collection | Shown as their own slice of the chart |
| Report: **Compliance 9 - Overall health and compliance** | Installed + Not required | Clients in the collection that were online in the last *N* days | Count against you. Devices offline longer are left out entirely |
| Reports **Compliance 2** and **3** | No percentage: counts of each state |  |  |
| Console: **Monitoring > Deployments** | Devices that report the deployment *Compliant*: nothing in it is Required | Every device the deployment targets | Count against you |

So MECM's compliance is:

> (Installed + Not required) ÷ devices counted

This is written in MECM's own code. See [The formula in MECM's code](#the-formula-in-mecms-code).

The more Not required devices in the collection, the better compliance appears to be. That's true whether they're Not required because they're a different OS, or because they're stranded below a minimum patch level.

### Example

A collection of 1,000 devices, and the Windows 11 24H2 monthly update:

| Devices | State | What they really are |
| --- | --- | --- |
| 550 | Installed | Up to date |
| 200 | Not required | Servers and other OSes: the update isn't for them |
| 150 | Not required | Windows 11 devices below the minimum patch level: stranded |
| 60 | Required | Windows 11 devices that need it |
| 40 | Unknown | Windows 11 devices that haven't scanned |

The *Compliance 1 - Overall compliance* report for this collection shows (550 + 200 + 150) ÷ 1,000 = **90% compliant**.

800 of the devices run Windows 11 and should have the update. 550 of them do: **69%** are actually **compliant**.

The 150 stranded devices are the worst patched in the collection; they are on the May 2025 patch or earlier, they are 1.5 years out of date, *and they raise the compliance score instead of lowering it.*

## Hidden minimum patch levels

Cumulative updates carry a minimum build that isn't published anywhere. A device below it doesn't fail the update. It finds the update Not required.

The update's own KB article doesn't mention it either. The November 2026 Windows Server 2025 article (KB5131080) has a *Before you install this update* section. It lists a servicing stack version, and a checkpoint update (KB5043080, build 26100.1742) for installing by hand. The servicing stack it lists ships inside the update itself. The only earlier update it names is the checkpoint, KB5043080, which is build 26100.1742. A server on 26100.1742 has that checkpoint, yet WSUS evaluates the update as Not required and doesn't install it, because the hidden minimum is 26100.4349.

Every cumulative update supersedes the older ones. Supersedence rules expire the older ones after a few months. Once the last update without the minimum is expired, a device below the minimum has **no way forward** through your normal update deployments. It stays compliant, and falls further behind every month. The fix is to install the bridging update outside your normal update deployments: by hand, as an MECM package, or by [restoring it to your catalog](#restoring-an-expired-update).

### Current minimums

What the November 2026 cumulative update needs before it applies (x64):

| OS | Minimum build | The update that gets a device there | Minimum servicing stack | Also needs | Minimum since |
| --- | --- | --- | --- | --- | --- |
| Windows 10 Enterprise LTSB 2016 (1607) | 14393.**8246** | July 2025 (KB5062560) | 10.0.14393.9503 (September 2026 servicing stack update, KB5122874) | ESU licence, LTSB edition | October 2026 |
| Windows Server 2016 | 14393.**8246** | July 2025 (KB5062560) | 10.0.14393.7692 (January 2025 servicing stack update) |  | October 2026 |
| Windows 10 Enterprise LTSC 2019 (1809) | 17763.**7558** | July 2025 (KB5062557) | 10.0.17763.2090 (KB5005112, August 2021) | LTSC edition | October 2026 |
| Windows Server 2019 | 17763.**7558** | July 2025 (KB5062557) | 10.0.17763.2090 (KB5005112, August 2021) |  | October 2026 |
| Windows 10 Enterprise LTSC 2021 (21H2) | 19044.**6093** | July 2025 (KB5062554) |  | LTSC edition | October 2026 |
| Windows 10 22H2 | 19045.**6456** | October 2025 (KB5066791) |  | ESU licence, Year 2 or later | November 2025 |
| Windows Server 2022 | 20348.**3932** | July 2025 (KB5062572) |  |  | October 2026 |
| Windows 11 23H2 | 22631.**5624** | July 2025 (KB5062552) |  | Not Home or Pro | October 2026 |
| Windows 11 24H2 | 26100.**4349** | June 2025 (KB5060842) |  | Not Home or Pro | October 2026 |
| Windows Server 2025 | 26100.**4349** | June 2025 (KB5060842) |  |  | October 2026 |
| Windows 11 25H2 | none yet |  |  |  |  |
| Windows 11 26H1 | none yet |  |  |  |  |
| Windows 11 26H2 | none yet |  |  |  |  |

What this shows:

- **Most minimums arrived together, in October 2026.** Before that, every cumulative update for these releases applied all the way back to the original build.
- **The minimum is 15 to 16 months behind the update.** October 2026 updates need June or July 2025.
- **Windows 10 22H2 is different.** Its minimum is the last update before ESU started, and it applies from the first ESU update.
- **Windows 11 25H2 and later have no minimum yet.** 24H2 got one two years after release, so expect the same.
- **Devices built from old media or images are most at risk.** A server built today from the Windows Server 2025 release image is on 26100.1742. Every update from October 2026 is Not required on it. When the September 2026 patch is expired from your WSUS environment, following the settings you have on your SUP, you will not be able to patch them through MECM.

### The way forward for a device below the minimum

1. Find the newest cumulative update **without** the minimum. For most releases above, that's the **September 2026** update. For Windows 10 22H2 it's **October 2025** (KB5066791).
2. Deploy it, if it's still in your catalog and not expired. Restart and scan again.
3. The current update now applies.

If it's already expired, you have two choices:

- **Restore it** to your catalog and deploy it. See [Restoring an expired update](#restoring-an-expired-update).
- **Install it outside MECM's update deployments.** Download it from the Microsoft Update Catalog, and install it by hand or as an MECM package.

### Restoring an expired update

MECM expires superseded updates after the time set on your software update point. WSUS cleanup can then decline them, or delete them. To bring one back:

1. **Find the update you need.** It's the "way forward" update for the device's release in the steps above.
2. **Raise the supersedence setting.** In **Administration > Site Configuration > Sites**, open **Configure Site Components > Software Update Point**. On the **Supersedence Rules** tab, raise the number of months a superseded update is kept before it expires. It must be more than the update's age, counted from the release of the update that superseded it. Do this first, so the next sync doesn't expire the update again.
3. **Check that WSUS still has it.** In the WSUS console, search for the KB number with the approval filter set to **Any**.
    - **Declined:** right-click it, choose **Approve**, and set **Not approved**. That clears the decline. Don't approve it for install: MECM handles that.
    - **Not there:** WSUS cleanup deleted it. Import it again from the Microsoft Update Catalog. See Microsoft's *WSUS and the Catalog Site* article: the console's **Import Updates** button needs Internet Explorer, so Microsoft documents a PowerShell way.
4. **Synchronize.** In **Software Library > Software Updates > All Software Updates**, choose **Synchronize Software Updates**. Check `wsyncmgr.log` for the end of the sync. If the update is still expired, wait for the next scheduled sync.
5. **Deploy it** to a collection of the stranded devices only. While it's deployed, cleanup won't remove it.
6. **Check the devices.** After they install it and restart, their next scan finds the current update Required.
7. **Set the supersedence setting back,** once the devices are on the current update.

### Older minimums

These are older minimums we found. Most are servicing stack minimums. "Seen in" is the earliest update we could check, so some started earlier.

| OS | Minimum | Seen in |
| --- | --- | --- |
| Windows 10 1607 / Server 2016 | Servicing stack 10.0.14393.2272 | 2019 updates |
| Windows 10 1607 / Server 2016 | Servicing stack 10.0.14393.2963 | 2023 updates onwards |
| Windows 10 1607 / Server 2016 | Servicing stack 10.0.14393.4227 | 2023 updates onwards |
| Windows 10 1607 / Server 2016 | Servicing stack 10.0.14393.7692 | January 2025 onwards |
| Windows 10 1809 / Server 2019 | Servicing stack 10.0.17763.1934 | May 2021 updates |
| Windows 10 1809 / Server 2019 | Servicing stack 10.0.17763.2090 | 2025 updates onwards; still required |
| Windows 10 2004 / 20H2 | Servicing stack 10.0.19041.504 | Every update we saw |

### Enablement packages

Each Windows 10 enablement package has its own minimum. Below it, the package is Not required, so the device can't move to the next release.

| Enablement package | Minimum revision | Minimum servicing stack |
| --- | --- | --- |
| 20H2 (KB4562830) | revision **506** or later (the September 2020 update is 19041.508) | 10.0.19041.153 |
| 21H1 (KB5000736) | revision **844** or later (KB4601382, February 2021 optional update) | 10.0.19041.153 |
| 21H2 (KB5003791) | revision **1202** or later (KB5005101, 1 September 2021 optional update) | 10.0.19041.153 |
| 22H2 (KB5015684) | revision **1865** or later (KB5015878, July 2022 optional update) | 10.0.19041.153 |

The build number changes with the release (19041 to 19045), but the revision after the dot is shared. A 21H2 device on 19044.1865 or later can take the 22H2 enablement package.

## How Steep fixes this

Steep doesn't use scan results to decide whether a device is patched. It knows what the device is running, and what it should be running:

1. **What the device is.** From MECM discovery, hardware inventory and Active Directory, Steep reads each device's OS, edition, channel (GA or LTSC), release (for example 24H2), build and build revision. It uses the language-neutral values (build numbers and the edition's SKU), never the localized OS name.
2. **What Microsoft has released.** Steep knows every monthly update for each release, and when each release, edition and channel reaches end of support. The list comes from Microsoft sources online and does not rely on MECM, so it isn't comparing potentially bad information against bad information.
3. **What your site can deploy.** Steep checks whether your software update point syncs each OS's product, and whether its catalog is up to date.
4. **The comparison.** Steep compares the device's build revision to the latest update for its release. The device is **Current**, **Within grace** (last month's update, still inside your grace period), **Behind** (with how far behind), or **Out of support**.

A stranded device, a missing servicing stack, an edition or channel past its end of support, a missing ESU licence or a failed scan doesn't change that answer. The build revision still shows exactly which update the device is on, and Steep tells you it's out of date.

Steep doesn't guess. It doesn't need a WSUS scan to know a device is behind.

See [Patch compliance](index.md).

## Technical details

### Where the minimum is written

The minimum is in the update's metadata in WSUS (SUSDB). It's written in one of two ways.

**Windows 11 and Windows Server 2025:** a rule inside the update. This is the November 2026 Windows Server 2025 update (KB5131080):

```xml
<IsInstallable><And>
  <And><Not><DeviceAttribute Name="HonorWufBDeferrals" Type="String" Comparison="EqualTo" Value="1" /></Not></And>
  <DeviceAttribute Name="OSVersion" Type="Version" Comparison="GreaterThanOrEqualTo" Value="10.0.26100.4349" />
  <DeviceAttribute Name="OSVersion" Type="Version" Comparison="LessThan" Value="10.0.26101.0" />
</And></IsInstallable>
```

The update is installable only if the device doesn't honour Windows Update for Business deferrals, and its OS version is from 10.0.26100.4349 up to (not including) 10.0.26101.0.

**Windows 10 and Windows Server 2016 to 2022:** a prerequisite. A prerequisite is another catalog entry that must be true first. These are **detectoids**: hidden entries that install nothing and only check the device. Microsoft names them after the month they need. For example:

```xml
<!-- RS5_2025-07B+ : Windows 10 1809 and Windows Server 2019 -->
<IsInstalled><b.RegDword Key="HKEY_LOCAL_MACHINE" Subkey="SOFTWARE\Microsoft\Windows NT\CurrentVersion"
  Value="UBR" Comparison="GreaterThanOrEqualTo" Data="7558" /></IsInstalled>
```

UBR is the revision: the last part of the build number (17763.**7558**). Servicing stack minimums read the version under `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\SideBySide\Winners\amd64_microsoft-windows-servicingstack_...\10.0`.

| Detectoid | Check |
| --- | --- |
| RS1_2025-07B+ | Windows 10 1607 / Server 2016: UBR ≥ 8246 |
| RS5_2025-07B+ | Windows 10 1809 / Server 2019: UBR ≥ 7558 |
| Win10_21H2_2025-07B+ | Windows 10 21H2: UBR ≥ 6093 |
| Vb_2025-10B+ | Windows 10 22H2: UBR ≥ 6456 |
| Srv2022_2025-07B+ | Windows Server 2022: UBR ≥ 3932 |
| RS1Client-2026.09B-SSU | Windows 10 1607: servicing stack ≥ 10.0.14393.9503 |
| 2025.01B_RS1_SSU | Windows 10 1607 / Server 2016: servicing stack ≥ 10.0.14393.7692 |
| 7C2021_SSUPre-Req_RS5 | Windows 10 1809 / Server 2019: servicing stack ≥ 10.0.17763.2090 |
| Win10-22H2-ESU-Year23 | Windows 10 22H2: ESU Year 2 or 3 licence, or Windows 365 / Azure / consumer ESU eligibility |
| Windows101607Client_ESU_Year_123 | Windows 10 1607: ESU Year 1, 2 or 3 licence, LTSB edition |
| Windows1022H2EKB | 22H2 enablement package: UBR ≥ 1865, servicing stack ≥ 10.0.19041.153 |

### Where MECM keeps the states

| Object | What it holds |
| --- | --- |
| `Update_ComplianceStatus` (table) | One row per device and update for Required (2) and Installed (3). Not required (1) is stored only for software update groups. |
| `v_UpdateComplianceStatus` | The table's rows with Status above 1: Required and Installed only. |
| `v_Update_ComplianceStatusAll` | Every update for every client. Fills in Not required (1) when the device's last scan used a catalog that already had the update, otherwise Unknown (0). |
| `v_Update_ComplianceStatusReported` | Required, Installed, and Not required for every update the device scanned. |
| `vSMS_SoftwareUpdate` | The console's *Percent Compliant*: (NumPresent + NumNotApplicable) ÷ NumTotal. |
| `fn_ListAuthListCIs` | The same for software update groups. |
| `fn_UpdateSummaryPerCollection`, `v_UpdateSummaryPerCollection` | Per-collection counts used by the reports. NumNotApplicable = devices that scanned − Required − Installed. |

### The formula in MECM's code

In the site database and the reports, `NumPresent` is Installed, `NumNotApplicable` is Not required, `NumMissing` is Required, and `NumTotal` is every device counted. Unknown devices are in `NumTotal` but not in the other three.

The console's *Percent Compliant* for **All Software Updates**, from the view `vSMS_SoftwareUpdate`:

```sql
PercentCompliant=convert(int, round(100.0*convert(float, isnull(cs.NumPresent, 0) + isnull(cs.NumNotApplicable, 0))/isnull(nullif(cs.NumTotal, 0), 1), 0))
```

The same for **Software Update Groups**, from the function `fn_ListAuthListCIs`:

```sql
, NumCompliant=isnull(cs.NumPresent, 0)+isnull(cs.NumNotApplicable, 0)
, PercentCompliant=100*(isNULL(cs.NumPresent, 0) + isNULL(cs.NumNotApplicable, 0))/isNULL(nullif(cs.NumTotal, 0), 1)
```

The report **Compliance 1 - Overall compliance** puts Installed and Not required together as state 1, then divides each state by the collection's total:

```sql
PComputers=convert(float, isnull(cs.NumberOfComputers, 0)*100.00) / isnull(nullif(cs.NumTotal, 0), 1),
...
from (select CI_ID, NumTotal, [0]=NumUnknown, [1]=NumPresent+NumNotApplicable, [2]=NumMissing
```

State 1 is named **Compliant** in MECM's state names (`v_StateNames`, TopicType 300). The chart labels Installed and Not required devices together as Compliant.

These excerpts are from a Configuration Manager current branch site database and its built-in Reporting Services reports.

### Where the edition check is written

Windows 11 updates list the allowed editions inside the update, by SKU number. This is from the November 2026 Windows 11 23H2 update, shortened:

```xml
<IsInstallable><And>
  <Or>
    <DeviceAttribute Name="OSSkuId" Type="String" Comparison="EqualTo" Value="4" />   <!-- Enterprise -->
    <DeviceAttribute Name="OSSkuId" Type="String" Comparison="EqualTo" Value="121" /> <!-- Education -->
    <DeviceAttribute Name="OSSkuId" Type="String" Comparison="EqualTo" Value="188" /> <!-- IoT Enterprise -->
    ...
  </Or>
</And></IsInstallable>
```

Home (SKU 101) and Pro (SKU 48) aren't in the list. Windows 10 and Windows Server use detectoids that compare `EditionID` in the registry, for example `Win10Version21H2_LTSC` (`EnterpriseS`, `EnterpriseSN`, `IoTEnterpriseS` and a few others).

### How we found it

We read every x64 cumulative update, servicing stack update and enablement package for these releases from a WSUS database (SUSDB), with their rules and every prerequisite. Read-only queries against `tbXml` (the rules) and `tbPrerequisite`.

### What we can't see

- A WSUS database only holds the updates its software update point synced. Updates removed by WSUS cleanup lose their rules too. There may be older minimums for releases where the catalog has gaps. For Windows 10 22H2 we couldn't see the updates from 2023 to mid-2025.
- Only x64 was checked. Arm64 updates have their own rules.
- The update that sets a build is from Microsoft's release notes. The detectoid names agree with them.
