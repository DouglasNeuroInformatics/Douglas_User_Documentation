# Safety and Security

The safety and security of data stored at the DNP is of utmost importance.
We implement a number of security features to provide defense-in-depth for access to the computer systems and data.

## Physical Access and Safety

All DNP servers and workstations are located within locked areas of the Douglas Research Centre. Servers are stored
in locked and access restricted server rooms within the Douglas.

All workstations auto-lock when users leave them unattended for more than 5 minutes.
No data is stored directly on workstations, ensuring data-exfiltration risk from theft is minimized.

Servers are physically separated across the Douglas campus with continuous backups between them for disaster recovery.

## System Security

DNP compute infrastructure within the Douglas Research Centre is separate from DNP web services, which are hosted
externally. All DNP systems run Ubuntu Long Term Support (LTS) releases, and root access on all machines is restricted
to authorized DNP system administration staff.

DNP has an active project to harden default system configurations toward alignment with ISO/IEC 27001. This work is
ongoing and is not yet complete.

## Data Safety and Security

Network File System (NFS) security is managed via IP limits that restrict access to authorized DNP workstations,
relying on the access controls to the network managed by Douglas IT. Storage allocations are mounted on-demand
providing some obfuscation for mount names. All mount exports are exported with `root_squash` to enforce minimal
permissions to workstations in the event of local compromise.

Permissions for all storage allocations are user and research-group based (UNIX users/groups), with default
permissions for newly created files owned by the user and group, and default read-only access for research group
members. Access Control Lists (ACLs) advanced permissions are available to provide additional targeted access for
other groups or users in addition to the owning user and research group.

All data storage has fine-to-coarse historical snapshots enabled, allowing recovery of deleted or modified files out to
6 months prior.

## User Account Security

User accounts are password protected with minimum complexity requirements based on entropy measurements of passwords.
Passwords are regularly audited for weaknesses against compromised password wordlists.
User accounts on creation are set to expire on timeframes appropriate with the student or employment position of the
users. Accounts are regularly audited for inactivity and disabled when idle.

Authentication is achieved via centralized Network Information Service (NIS).
NIS security is similarly managed via IP limits that restrict access to authorized DNP workstations.

## Administrative Access and Remote Access Policy
* **No `sudo` Access**\
  Administrative privileges (`sudo`) are strictly prohibited on all DNP machines. Users must run software within their own user space or load required packages via the environment module system / software quarantine.
<br><br>
* **Prohibited Software**\
  Installing or running unapproved third-party remote access tools (such as AnyDesk, TeamViewer, Chrome Remote Desktop, or VNC servers) is not permitted under any circumstances.
<br><br>
* **Approved Remote Access Methods**\
  All remote connections to DNP systems must be established exclusively through official, approved channels:
  * **SSH (Secure Shell):** Standard command-line terminal access. Off-campus SSH connections jump through `cicus03` (jump-only bastion) to workstations or `cicss05` and require two-factor authentication (TOTP) starting January 18, 2027. Refer to our [DNP remote access instructions](remote_access.md) for setup and host details.
  * **X2Go Client:** Graphical desktop access. Download the client installer from the official [X2Go Download Page](https://wiki.x2go.org/doku.php/download:start) or review our {ref}`DNP X2Go Configuration Guide <remote-desktop-access-with-x2go>`.
