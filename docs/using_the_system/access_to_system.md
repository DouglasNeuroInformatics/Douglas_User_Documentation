# Accessing the System

The platform can be accessed in a number of ways:

1. Physical access
2. Remote access within the Douglas

## Physical Access

Physical access to a suite of workstations is available inside the Douglas CIC,
contact the CIC Administrative Assistant (Louis Théroux) <louis.theroux.comtl@ssss.gouv.qc.ca> for keycard access.

## Remote Access within the Douglas

All workstations and storage servers are accessible within the Douglas Research Centre
network via `ssh`. Connect directly to a workstation (`cicws[01..50]`, `dnpws[01..50]`,
or `cichm01`) or to the storage server (`cicss05`) for bulk file transfers. Direct shell
logins to `cicus03` are disabled for regular users (`cicus03` serves as the SSH jump host
for off-campus connections only).

```{admonition} Playing nice
Neuroinformatics workstations all allow for multiple simultaneous users, please
make a best effort to choose a workstation not already being used by others.

The command [`who`](https://linuxize.com/post/who-command-in-linux/) can list
currently logged-in users, while [`htop`](https://htop.dev/) will show
a graphical display of the current state of CPU and Memory utilization.

In general, fewer users is better, as well as low CPU and
memory utilization (represented by the length of the horizontal coloured bars
in `htop`)

```

### Graphical Access

In addition to shell access on workstations via SSH, access to a full graphical
desktop is available via [X2GO](https://wiki.x2go.org/doku.php) which rides on SSH.
Install the local client, create a connection to a workstation and specify
the LXDE desktop type for a minimal-graphical-features remote desktop
with features equivalent to sitting at a workstation.


### Connecting via VS CODE

To use VS Code’s **Remote-SSH** feature to connect to internal hosts, always connect to a
workstation — **never directly to** `cicus03` or `cicss05` (direct logins to `cicus03` are
disabled, and VS Code Server is blocked on `cicss05`).

```{admonition} Notes on Connecting via the Gateway
Direct shell logins to the gateway (`cicus03`) are disabled for regular users.
To reach a workstation (e.g., `cicwsXX`) from outside the Douglas, you **must** use the
jump host flag (`-J`) and specify your target workstation in the SSH command. Starting
January 18, 2027, off-campus connections also require two-factor authentication (TOTP);
see {ref}`Remote Access <using_the_system/remote_access:two-factor authentication (totp)>`.
```

Please follow these steps to properly configure VS Code’s Remote SSH extension:

1. Open **Visual Studio Code**
2. Press `F1` (or `Ctrl+Shift+P`) to open the **Command Palette**
3. Type and select: `Remote-SSH: Connect to Host...`
![Alt text](vscode_command_palette.png "VSCODE command palette")
4. Click on: `Add New SSH Host...`
![Alt text](vscode_add_new_host.png "VSCODE configure host")
5. When prompted, enter the following command:
   ```
   ssh yourUserName@cicWorkstation
   ```
   OR (from outside the Douglas):
   ```
   ssh -J yourUserName@GatewayHost:portNumber yourUserName@cicWorkstation
   ```
```{Important}
Replace `yourUserName`, `GatewayHost`, and `portNumber` with your desired values.
```
6. Select a file to store this configuration to.
![Alt text](vscode_config_file.png "VSCODE file config")
7. Click on the **Open a Remote Window** icon located at the bottom left of the editor.
![Alt text](vscode_open_remote.png "VSCODE open remote connection")
8. Select **Connect to Host...**
![Alt text](vscode_connect_host.png "VSCODE connect to host")
9. When prompted, select **Linux** as the platform, and answer fingerprint and password prompts.
![Alt text](vscode_fingerprint.png "VSCODE fingerprint")
10. You can verify that you are connected to a host in the bottom left-hand corner.
![Alt text](vscode_connected.png "VSCODE connected")

