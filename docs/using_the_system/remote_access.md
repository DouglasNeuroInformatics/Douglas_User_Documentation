# Remote Access (from outside the Douglas)

This page describes how to work with the Douglas Neuroinformatics Platform (DNP/CIC)
**from outside the Douglas Research Centre network** from any off-site location.

If you are connecting from a machine already on the Douglas network,
**you do not need the gateway**. Follow {ref}`Accessing the System<using_the_system/access_to_system:accessing the system>` instead.


```{admonition} Your gateway address and port
:class: important

Throughout this page, `GatewayHost` and `portNumber` are **placeholders**.
The real gateway hostname and SSH port were sent to you in the **onboarding email
you received when your account was created**
```

## How remote access works

From outside the Douglas, you reach the platform through a single public **gateway**
that listens for `ssh` on a non-standard port (`portNumber`) and forwards to `cicus03`.

**`cicus03` is a jump host (bastion) only.** Direct shell logins, direct remote commands
(`rsync`), and direct file transfers (`scp`, `sftp`) to `cicus03` are disabled for regular
users. Instead, jump through the gateway using SSH `ProxyJump` (`-J`) directly to an
available **workstation** (`cicws01`–`cicws50`, `dnpws01`–`dnpws50`, or `cichm01`) or to
the storage server (`cicss05` for bulk file transfers). A workstation's hostname can be
found in the terminal or on a sticker located on the physical machine.

![Login Workflow](login-workflow.png "Login Workflow")

## Two-factor authentication (TOTP)

Starting **Monday, January 18, 2027**, off-campus SSH connections through the gateway
require a 6-digit authenticator code from a TOTP authenticator app (such as Google
Authenticator, Aegis, 2FAS, 1Password, or Apple Passwords) in addition to your SSH key
or password.

- **On campus (Douglas / lab networks):** You do not need an authenticator code. Connect
  directly to workstations or `cicss05` without the gateway.
- **Transition period (early January through January 17, 2027):** Enrollment is open while
  unenrolled off-campus logins continue to work.
- **Enforcement (starting Monday, January 18, 2027):** Unenrolled accounts are blocked
  from off-campus SSH until enrolled.
- **30-second code window:** Each authenticator code can only be used once per 30-second
  window. If you open a second off-campus connection immediately, wait for the next code
  (or use SSH `ControlMaster` on macOS/Linux as shown below; built-in Windows OpenSSH does
  not support `ControlMaster`).
- **Automated off-campus jobs:** Non-interactive off-campus `BatchMode` scripts and
  automated off-campus cron jobs are not supported once two-factor authentication is
  enforced.

```{admonition} How to enroll before January 18
:class: important

Email [support@douglasneuroinformatics.ca](mailto:support@douglasneuroinformatics.ca) to
book a quick in-person (or brief video) setup session. We will generate your QR code and
emergency backup codes during the session. For security, we do not send QR codes or backup
codes by email or chat.
```

## Prerequisites:  SSH Client

In order to access machines remotely, you need a `ssh`/`rsync` client installed on your local machine.

- **Linux**: `ssh` and `rsync` are available out of the box, and graphical (X11)
  support is included.
- **MacOS**: `ssh` and `rsync` are available in the Terminal. For remote graphics, install [XQuartz](https://www.xquartz.org/).
- **Windows**: install
  [MobaXterm (Home Edition)](https://mobaxterm.mobatek.net/download-home-edition.html),
  which provides a Linux-like terminal with `ssh` and `rsync` and built-in graphics
  support.
  - Use **"Start local terminal"** in MobaXterm — **do not use the graphical "SSH" session option**.
  - Depending on the version you installed, MobaXterm may prompt you to install a missing
    plugin the first time; allow it.

## Connecting through the gateway via a terminal (SSH)

Connect directly to a workstation in one command using `-J` (`ProxyJump`), which uses the
gateway (`cicus03`) as a jump host:

```{code-block} bash
$ ssh -J <username>@GatewayHost:portNumber <username>@cicwsXX
<username>@cicwsXX $
```

*Replace `<username>`, `cicwsXX`, `GatewayHost`, and `portNumber` with your own values.
Permitted jump targets are workstations (`cicws01`–`cicws50`, `dnpws01`–`dnpws50`,
`cichm01`) and `cicss05` (for file transfers).*

Direct shell logins (`ssh -p portNumber <username>@GatewayHost`) are disabled and print a
jump-host notice before disconnecting.

````{admonition} Pro tip - save it in your SSH config
:class: tip

To avoid retyping the jump host every time—and on macOS/Linux to reuse one
two-factor-authenticated gateway connection across terminals, `rsync`, `scp`, and VS Code
Remote for up to 2 hours—add the following to `~/.ssh/config` on your personal machine:

```{code-block} text
Host dnp-gateway
    HostName GatewayHost
    Port portNumber
    User <username>
    ControlMaster auto
    ControlPath ~/.ssh/cm-%r@%h:%p
    ControlPersist 2h

Host cicws* dnpws* cichm01 cicss05
    User <username>
    ProxyJump dnp-gateway
    ServerAliveInterval 60
```

Then run `ssh cicwsXX` or `sftp cicss05` directly. (`ServerAliveInterval 60` keeps quiet
sessions from hitting the 2-hour idle channel timeout. Built-in Windows OpenSSH does not
support `ControlMaster`, so omit the three `Control*` lines there.)
````

## Transferring data remotely

Data transfers are easiest with [`rsync`](https://linux.die.net/man/1/rsync), which
supports resuming interrupted transfers. Because direct transfers to the gateway
(`cicus03`) are disabled, jump through the gateway to `cicss05` (recommended for `/data`
transfers) or to a workstation (`cicwsXX`). Run these commands **on your personal computer**:

```{code-block} bash
# Copy FROM your personal machine TO the DNP
$ rsync -avz -e 'ssh -J <username>@GatewayHost:portNumber' /path/to/local/files/* <username>@cicss05:/path/to/save/files

# Copy FROM the DNP TO your personal machine
$ rsync -avz -e 'ssh -J <username>@GatewayHost:portNumber' <username>@cicss05:/path/to/remote/files /path/to/save/locally

# Interactive SFTP through the gateway to cicss05
$ sftp -J <username>@GatewayHost:portNumber <username>@cicss05
```

Note: Regular globbing (`*`) and other shell tricks work as expected over `rsync`.

```{admonition} Direct sftp or scp to the gateway prints only "Connection closed"
:class: warning

OpenSSH hides error banners on subsystem sessions, so running `sftp` or modern `scp`
directly against `GatewayHost` (`cicus03`) fails with only `Connection closed`. Always
jump through the gateway (`-J`) to `cicss05` or a workstation instead.
```

````{admonition} External data transfers to the DNP must be initiated from the DNP
:class: warning

Do not log into an external system, such as a [Digital Research Alliance of Canada (DRAC)](https://www.alliancecan.ca/en) server, and PUSH data to DNP using rsync or similar tools.

Any data transfer between an external system and the DNP must be initiated from a DNP computer. **In practice, this means you should log into a DNP workstation or server and run the transfer from there**.

```{code-block} bash
# COPY data (PUSH) from a DNP machine to a DRAC server
$ rsync -avz /path/to/files/on/cic <username>@trillium.scinet.utoronto.ca:/path/to/save

# RETRIEVE data (PULL) from a DRAC server to a DNP machine 
$ rsync -avz <username>@trillium.scinet.utoronto.ca:/path/to/files/on/drac /path/to/save
```
````
```{admonition} Graphical transfer tools (Windows)
:class: info

Direct SFTP connections to `GatewayHost:portNumber` fail because `cicus03` is a jump host
only. Windows users who prefer a graphical interface can use
[WinSCP](https://winscp.net/eng/download.php) configured to connect to `cicss05` (or a
workstation) with `GatewayHost` and `portNumber` set under **Advanced → Connection →
Tunnel**. Alternatively, run `sftp -J` or `rsync` inside MobaXterm's local terminal (see
the [MobaXterm documentation on paths](https://mobaxterm.mobatek.net/documentation.html#2_2_3)).
```

## Running software remotely

Once you are on your workstation, the terminal and the
{ref}`software modules<using_the_system/access_to_software:access to software>`
behave exactly as they would if you were sitting at the machine. Run individual
commands directly, or submit jobs with `qbatch`.

```{admonition} Keep long jobs alive with tmux or screen (2-hour idle timeout)
:class: important

Jump connections through the gateway (`cicus03`) with no traffic for **2 hours** close
automatically, including a terminal waiting on a quiet foreground command. A dropped
network connection will also kill any foreground command. Set `ServerAliveInterval 60` in
your SSH config and run long jobs inside a terminal multiplexer with
[`tmux`](https://linuxize.com/post/getting-started-with-tmux/) or
[`screen`](https://linuxize.com/post/how-to-use-linux-screen/) (both are installed) so
they keep running after you disconnect and you can reconnect to them later.
```

For MATLAB without the GUI, start it with:  `matlab -nodesktop`

## Remote graphics (X11 forwarding)

Linux can forward graphical applications back to your machine over SSH, but a number of moving parts must be
coordinated:

1. You need a local X server: **MobaXterm** on Windows, **XQuartz** on macOS; Linux has
   everything already.
2. Connect **directly to your workstation** through the gateway as a jump host, adding
   `-Y` to enable trusted X11 forwarding:

```{code-block} bash
$ ssh -Y -J <username>@GatewayHost:portNumber <username>@cicwsXX
```

If you are on an older SSH version, you may need the
[workaround described here](https://superuser.com/a/1204734/1113768).

For 3D/OpenGL software (like `Display` from the minc-toolkit), after opening your terminal run `module load remotemesa`.
However, if you connected with X2Go, don't load the module and use the `vglrun <command>` instead.

```{admonition} Expect it to be slow
:class: note

X11 forwarding sends rendering instructions over the network and will be slow regardless
of your connection. For an interactive desktop, use **X2Go** instead.
```

(remote-desktop-access-with-x2go)=
## Remote desktop access with X2Go

[X2Go](https://wiki.x2go.org/doku.php) gives you a full graphical desktop on your
workstation and is far more responsive/faster than raw X11 forwarding. To use it, Install the
[X2Go client](https://wiki.x2go.org/doku.php/doc:installation:x2goclient) on your personal computer, and then create a
new session with the settings highlighted below (use **your** username and workstation):

![X2Go session preferences, with the gateway entered as the proxy server](x2go_session_preferences.png "X2Go session preferences")

**Pick a workstation you normally use and set the Display resolution (1024×768 or higher) for a usable desktop.**

```{admonition} Sessions survive disconnects
:class: tip

If your connection drops or you close the X2Go window, your session and programs keep
running on the workstation — just reconnect to resume where you left off.
```

For 3D software in a fresh install, launch it with `vglrun <command>`.

### Opening a terminal inside the X2Go desktop

Once the LXDE desktop loads, open the application menu in the bottom-left corner:

![Opening the LXDE application menu in X2Go](x2go_open_terminal_menu.png "X2Go application menu")

Then choose **System Tools → LXTerminal** to get a command-line terminal:

![Selecting the terminal under System Tools](x2go_open_terminal_submenu.png "X2Go System Tools menu")

## Working on your own machine

If you would rather process data locally, a couple of options approximate the CIC
environment:

- **[MINC-VM](https://github.com/CoBrALab/MINC-VM)** is a virtual machine (a "computer in
  a box") that contains an approximation of the CIC modules. Run it with
  [VirtualBox](https://www.virtualbox.org/wiki/Downloads); prebuilt images are at
  [packages.bic.mni.mcgill.ca](https://packages.bic.mni.mcgill.ca/virtual-machines/).
  Additional packages such as AFNI and FSL can be installed inside the VM via NeuroDebian
  (`apt-get install ...`).
- **MATLAB** is available to McGill members through the
  [TAH portal](https://www.mathworks.com/academia/tah-portal/mcgill-university-30521249.html).

```{admonition} Support for personal machines is limited
:class: note

Personal machines vary enormously, so support is limited. **Most neuroscience software
is not available on Windows**. Email [support@douglasneuroinformatics.ca](mailto:support@douglasneuroinformatics.ca) to get help finding software.
```
## Verify your setup

As a quick test that everything is working end to end:

- Log in to your workstation through the gateway:
  `ssh -J <username>@GatewayHost:portNumber <username>@cicwsXX`
- Create and edit a text file:
  `nano /scratch/$USER/test.txt`
- Copy the file to your personal computer (using `rsync -e 'ssh -J ...'`, `sftp -J`, or
  WinSCP tunneled through the gateway) and edit it with a local editor.
- Copy the file back to the DNP and confirm your changes with
  `cat /scratch/$USER/test.txt`.

## Using the Alliance / Compute Canada

If your lab has a DRAC / Compute Canada account, remote work can also be done there
using the Alliance modules; access and data copying use the same `ssh`/`rsync` tools described above.

CIC-like tools are hosted on Trillium via the `mchakrav` group. For access and assistance in getting software set up there, contact
[support@douglasneuroinformatics.ca](mailto:support@douglasneuroinformatics.ca)
