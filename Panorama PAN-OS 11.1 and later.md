# Upgrade Panorama to PAN-OS 11.1 and Later Releases

## 1. Review Upgrade Requirements

Before upgrading Panorama, refer to the **Release Notes** to identify the minimum content release version required for PAN-OS 11.1.

### Determine the Upgrade Path

Determine the upgrade path to PAN-OS 11.1 and later releases.

> **Note:** To skip the installation of any feature release version between the current PAN-OS version and a higher version, ensure that both the base and maintenance releases are available on the same Secure Copy Protocol (SCP) server.

---

## 2. Back Up the Panorama Configuration

Save a backup of the current Panorama configuration file. This backup can be used to restore the configuration if problems occur during the upgrade.

> **Best Practice:** Although Panorama automatically creates a configuration backup, Palo Alto Networks recommends creating and storing an external backup before upgrading.

### Procedure

1. Log in to the Panorama web interface.
2. Navigate to **Panorama > Setup > Operations**.
3. Select **Save named Panorama configuration snapshot**.
4. Enter a **Name** for the configuration and click **OK**.
5. Select **Export named Panorama configuration snapshot**.
6. Select the configuration snapshot saved in the previous step.
7. Click **OK**.
8. Save the exported file to a location external to Panorama.

---

## 3. Download the Latest Content Updates

Download the latest content updates to a host that can connect to Panorama and upload content using either:

- Secure Copy Protocol (SCP)
- HTTPS

> **Recommendation:** Palo Alto Networks highly recommends that Panorama, Log Collectors, and all managed firewalls run the same content release version.

> **Note:** If content updates are not required at this time, skip to Step 5.

### Prerequisites

- Refer to the **Release Notes** for the minimum content release version required for the target Panorama software release.
- If upgrading Log Collectors and firewalls to a particular release, Panorama must first be upgraded to that release or a later version.
- For a Panorama virtual appliance, verify that the instance meets the **Setup Prerequisites for the Panorama Virtual Appliance**.

### Procedure

1. From a host with internet access, log in to the **Palo Alto Networks Customer Support** website.
2. Navigate to **Resources > Updates > Dynamic Updates**.
3. Download the appropriate content updates.
4. Save the downloaded files to the host.
5. Repeat the process for each content type that requires updating.

---

## 4. Enable Required TCP Ports

Ensure that the following TCP ports are enabled on the network to allow communication between Log Collectors.

| Protocol | Port | Purpose |
|---|---|---|
| TCP | 9300 | Inter-Log Collector communication |
| TCP | 9301 | Inter-Log Collector communication |
| TCP | 9302 | Inter-Log Collector communication |

---

## 5. Install the Latest Content Updates

Content updates must be installed before software updates.

### Important Considerations

- Upgrade managed firewalls to PAN-OS 11.1 from Panorama first, and then upgrade Log Collectors before installing the updates on the Panorama management server.
- Install the **Applications** or **Applications and Threats** update first.
- Install other updates individually, in any order:
  - Antivirus
  - WildFire
  - URL Filtering

> **Note:** Regardless of whether the subscription includes Applications and Threats content, Panorama only installs and requires Applications content.

For additional information, refer to **Panorama, Log Collector, Firewall, and WildFire Version Compatibility**.

### Procedure

Log in to the Panorama web interface and perform the following steps for each content type:

1. Navigate to **Panorama > Dynamic Updates**.
2. Click **Upload**.
3. Select the content **Type**.
4. Click **Browse** and locate the previously downloaded update.
5. Select the update and click **OK**.
6. Select **Install From File**.
7. Select the **Package Type**.
8. Click **OK**.

---

## 6. Upload Compatible Panorama Plugins

Upload the plugin versions supported on PAN-OS 11.1 or later for all plugins currently installed on Panorama.

Refer to the **Compatibility Matrix** to identify the supported plugin versions for the target release.

### Important Considerations

- This step is required when upgrading Panorama from PAN-OS 11.0 to PAN-OS 11.1 or later.
- The upgrade is blocked if the supported plugin versions have not been downloaded.
- Downloaded plugins are installed after Panorama successfully upgrades.
- If a plugin does not install automatically, it must be installed manually after the upgrade.

> **PAN-OS 12.1.2 and later:** Compatible plugins are automatically downloaded with the Panorama software image. Manual identification and downloading of compatible plugin versions are no longer required.

### Procedure

#### 6.1. Download Compatible Plugins

1. Log in to the **Palo Alto Networks Support Portal**.
2. Navigate to **Updates > Software Updates**.
3. Select the plugin from the drop-down menu.
4. Download the plugin version supported by the target PAN-OS release.
5. Repeat for every plugin currently installed on Panorama.

#### 6.2. Upload Plugins to Panorama

1. Log in to the Panorama web interface.
2. Navigate to **Panorama > Plugins**.
3. Click **Upload**.
4. Select the previously downloaded plugin.
5. Repeat for all installed plugins.

---

## 7. Download the PAN-OS Software Image

Download the target PAN-OS release image to a host that can upload the software to Panorama using SCP or HTTPS.

### Procedure

1. From a host with internet access, log in to the **Palo Alto Networks Customer Support** website.
2. Navigate to **Updates > Software Updates**.
3. Locate the software image corresponding to the Panorama deployment type.

### Software Image Examples

| Deployment Type | Example Image |
|---|---|
| M-Series Appliance | `Panorama_m-11.1.0` |
| Panorama Virtual Appliance | `Panorama_pc-11.1.0` |

To quickly locate Panorama images, use the **Content By** filter:

- **Panorama M Images:** M-Series appliances.
- **Panorama Updates:** Virtual appliances.

> **PAN-OS 11.1.3 and later:** By default, the portal displays preferred releases. Select **Other** in the **Release type** field to display additional available releases.

4. Click the appropriate filename.
5. Save the software image to the host.

---

## 8. Upgrade Panorama to PAN-OS 11.1 or Later

### 8.1. Upload the Software Image

1. Log in to the Panorama web interface.
2. Navigate to **Panorama > Software**.
3. Click **Upload**.
4. Browse to the location containing the downloaded PAN-OS image.
5. Select the software image.
6. If Panorama is configured in High Availability (HA), select **Sync To Peer** to transfer the software image to the secondary peer.
7. Click **OK**.

### 8.2. Review Log Collector Notifications

**Applies to:**

- Panorama mode only.
- PAN-OS 11.1.2 and later 11.1 releases.

If a local Log Collector contains logs generated by PAN-OS 10.0 or earlier, Panorama displays a notification when attempting to install the software.

The notification indicates that affected logs will be deleted during the upgrade and will no longer be searchable or viewable after the upgrade.

However, these logs can be recovered afterward.

The notification provides:

- Impacted log types.
- Impacted time frames for each log type.
- Required `debug logdb migrate-lc` commands.

**Required Action:**

1. Review the notification.
2. Copy all the listed `debug logdb migrate-lc` commands.
3. Save the commands for use after the upgrade.
4. Close the notification.

> **Important:** The notification is displayed only once. Copy the recovery commands before closing it.

### 8.3. Install the Software Image

1. Install the uploaded PAN-OS image.
2. Wait until the installation completes successfully.
3. Reboot Panorama.

#### Reboot Options

**Option A: Reboot Prompt Displayed**

1. Click **Yes** when prompted to reboot.
2. If a **CMS Login** prompt appears, press **Enter** without entering credentials.
3. Wait for the Panorama login prompt.
4. Enter the username and password configured during initial setup.

**Option B: No Reboot Prompt Displayed**

1. Navigate to **Panorama > Setup > Operations**.
2. Select **Reboot Panorama**.

> **HA Configuration:** If Panorama operates in HA, follow the dedicated **Upgrade Panorama in an HA Configuration** procedure.

Continue only after Panorama has successfully rebooted.

---

## 9. Recover Impacted Logs

**Applies to:**

- PAN-OS 11.1.2 and later releases.
- Panorama mode only.
- Environments with impacted logs generated by PAN-OS 10.0 or earlier.

### Procedure

1. Log in to the Panorama CLI.
2. Execute the `debug logdb migrate-lc` commands collected before the upgrade.
3. Run each command sequentially.
4. Wait for each command to complete before executing the next.

> **Important:** The recovery commands must not run simultaneously.

If the commands were not copied from the notification:

1. Open **Tasks** in the Panorama web interface.
2. Locate the failed **Install** job.
3. Review the job details to retrieve the required commands.

---

## 10. Verify Panorama Plugin Compatibility

After upgrading Panorama, verify that all installed plugins are compatible with PAN-OS 11.1 or the target release.

Refer to the **Compatibility Matrix** for supported versions.

### Procedure

1. Log in to the Panorama web interface.
2. Navigate to **Dashboard**.
3. Review the **General Information** widget.
4. Verify that compatible plugin versions were successfully installed.

Alternatively, use the Panorama CLI:

```bash
show plugins installed
```

If any plugin did not install:

1. Navigate to **Panorama > Plugins**.
2. Locate the affected plugin.
3. Install the version supported by the target PAN-OS release.
4. Repeat until all plugins are running compatible versions.

---

## 11. Upgrade Remaining Log Collectors

If the local Log Collector belongs to a Collector Group, upgrade the remaining Log Collectors in that group.

Ensure that the upgrade sequence follows the supported compatibility requirements.

---

## 12. Increase Panorama Virtual Appliance Memory

**Applies to:**

- Panorama virtual appliances.
- Panorama mode.
- PAN-OS 11.1 and later releases.

### Recommendation

After successfully upgrading, Palo Alto Networks recommends increasing the virtual appliance memory to:

**64 GB RAM**

This recommendation addresses increased system requirements and helps avoid:

- Logging performance issues.
- Management performance degradation.
- Operational performance problems caused by insufficient memory.

---

## 13. Upgrade Panorama and Managed Devices in FIPS-CC Mode

For environments using FIPS-CC mode, additional steps may be required to restore secure connectivity between Panorama and managed devices.

### Devices Requiring Re-Onboarding

The following devices may require secure connection status reset and re-onboarding:

1. Managed devices operating in FIPS-CC mode that were added to Panorama using a device registration authentication key.
2. Managed devices operating in normal mode that were added using a device registration authentication key.

This requirement applies to devices added to Panorama management while running PAN-OS 11.1 or later.

> **Exception:** Managed devices added to Panorama management while running PAN-OS 10.0 or earlier do not require re-onboarding.

Refer to **Upgrade Panorama and Managed Devices in FIPS-CC Mode** for the complete procedure.

---

## 14. Regenerate or Re-Import Certificates

**Applies to:** PAN-OS 10.2 and later releases.

If upgrading from PAN-OS 10.1 or earlier to PAN-OS 11.1, regenerate or re-import certificates to comply with **OpenSSL Security Level 2**.

If upgrading from PAN-OS 10.2 and certificates have already been regenerated or re-imported, this step can be skipped.

### Minimum Certificate Requirements

| Parameter | Minimum Requirement |
|---|---|
| RSA Key Size | 2048 bits |
| ECDSA Key Size | 256 bits |
| Digest Algorithm | SHA-256 or greater |

Refer to the **PAN-OS Administrator's Guide** or **Panorama Administrator's Guide** for certificate regeneration and import procedures.

---

## 15. Commit and Push the Configuration

After successfully upgrading Panorama and managed devices to PAN-OS 11.1 or later, perform a full **Commit and Push**.

### Procedure

1. Log in to the Panorama web interface.
2. Select **Commit > Commit and Push**.
3. Commit and push the Panorama-managed configuration to all managed devices.

### Important Considerations

A full Commit and Push is required before:

- Performing selective configuration pushes to managed devices.
- Using the improved shared configuration object management capabilities for multi-vsys firewalls managed by Panorama.

---

## 16. Upgrade Checklist

| # | Activity | Status |
|---|---|---|
| 1 | Review Release Notes and minimum content requirements | ☐ |
| 2 | Determine the supported upgrade path | ☐ |
| 3 | Back up and export the Panorama configuration | ☐ |
| 4 | Download required content updates | ☐ |
| 5 | Verify TCP ports 9300, 9301 and 9302 | ☐ |
| 6 | Install required content updates | ☐ |
| 7 | Download and upload compatible plugins | ☐ |
| 8 | Download the target PAN-OS software image | ☐ |
| 9 | Upload the image to Panorama | ☐ |
| 10 | Synchronize the image with the HA peer, if applicable | ☐ |
| 11 | Review log migration warnings and save recovery commands | ☐ |
| 12 | Install PAN-OS and reboot Panorama | ☐ |
| 13 | Recover impacted logs, if applicable | ☐ |
| 14 | Verify installed plugin compatibility | ☐ |
| 15 | Upgrade remaining Log Collectors | ☐ |
| 16 | Increase virtual appliance RAM to 64 GB, if applicable | ☐ |
| 17 | Complete FIPS-CC re-onboarding, if applicable | ☐ |
| 18 | Regenerate or re-import certificates, if required | ☐ |
| 19 | Perform full Commit and Push | ☐ |
