# KubeRover

KubeRover is a desktop app for Kubernetes. Browse cluster resources, edit YAML manifests, read logs, and open a container shell from one window.

**[Download the latest release](https://github.com/kuberover/releases/releases/latest)** · [All releases](https://github.com/kuberover/releases/releases)

## Choose a build

Open **Assets** on the release page. The **Source code** archives contain only the public README.

| Platform | File | Installation |
| --- | --- | --- |
| Windows x64 | Portable EXE | Save the file wherever you like and run it. The interface requires WebView2. |
| macOS on Apple Silicon | ARM64 ZIP | Extract the archive and move `KubeRover.app` to Applications. |
| Linux x64 and ARM64 | AppImage or DEB | Choose x64 for x86_64 or arm64 for aarch64. To run the AppImage, make it executable. To install the DEB, run `sudo apt install ./KubeRover-0.9.0-linux-x64.deb`, replacing x64 with arm64 if needed. Key storage requires Secret Service. |

### Signing and compatibility

- **Windows** may display a warning if your computer does not trust the internal ColibriLab certificate authority that issued the signing certificate.
- The **macOS** app has an ad hoc signature and has not been notarized by Apple. Gatekeeper may block it from opening.
- **Linux** packages are built on Ubuntu 24.04. Running the AppImage may require FUSE 2.

## Verify your download

Download `SHA256SUMS.txt` from the same release. Replace `FILE` with the name of the package you downloaded. Run the command for your platform and compare the SHA-256 hash with the entry for that package.

| Platform | Command |
| --- | --- |
| Windows PowerShell | `Get-FileHash -Algorithm SHA256 .\FILE` |
| macOS | `shasum -a 256 FILE` |
| Linux | `sha256sum FILE` |

## First launch and upgrades

You can explore the interface without a cluster. Press **F1** to open the guide for the current window. To connect to a cluster, use a kubeconfig file from a trusted source.

Close the previous version of KubeRover before upgrading. KubeRover reuses your profile, connections, and MCP settings.

If you upgrade from a version earlier than 0.8.0, KubeRover removes saved cluster groups and labels. Your connections remain intact. Write down any group names you need before upgrading.

If you upgrade from a version earlier than 0.7.0, per-cluster table settings do not carry over. Configure columns, sorting, and text wrapping once for each table type.

All features are available without a license for the first 30 days. After that, only Cost Monitoring, Security Center, the MCP server, and dependency diagrams require a license. Kubernetes permissions still apply.

In 0.9.0, highlighting is on by default in properties and logs. KubeRover keeps your saved preferences when you upgrade. All log windows share one highlighting setting.

## What's new in KubeRover 0.9.0

### Diagnostics

[feat] Open Incident Explorer from Navigation or from the properties or context menu of a Pod or Deployment. Compare container restarts, replica availability, and Kubernetes events with Prometheus CPU and memory charts on a single timeline. For a Pod, you can open all available Loki logs for the selected time range in the standard log viewer, regardless of the global line limit. Entries appear as they load. If you stop the download, the entries already loaded remain visible.

### Security Center

[feat] Use a single search field in Security Center to find partial matches in cell text, resource UIDs, and image digests. Opening Security Center from resource properties or the image rankings fills in the search field automatically. The summary and rankings update to reflect the search results.

### Tables and properties

[feat] Hover over a truncated table cell to read and copy its full text. Tooltips are on by default. You can turn them off under Settings → General → Tables and lists.

[feat] Value highlighting is now on by default in properties windows. KubeRover keeps your previous choice if you already selected a highlighting mode.

### Logs

[feat] The `{}` button toggles highlighting across all log windows, including Loki. Highlighting is on by default. KubeRover remembers your choice after a restart.
