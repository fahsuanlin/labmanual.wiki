# Mounting XNAT archive for analysis server

**Objective:** Establish a direct connection between the XNAT storage server (`larmor`) and the analysis server (`lin2`) to facilitate the efficient processing of the 10 TB neuroimaging dataset without duplicating files.

**Method:** Read-Only NFS (Network File System) Mount. 
*Warning: The mount MUST be configured as Read-Only (`ro`). Writing files directly into the XNAT archive from the analysis pipeline will bypass XNAT's PostgreSQL database and cause critical corruption.*

## Server Details
* **XNAT Server (Host):** `larmor` (Ubuntu 24.04 LTS) - IP: `10.85.63.95`
* **Analysis Server (Client):** `lin2` (CentOS/RHEL)
* **Internal Network:** `10.85.63.0/24`

---

## Phase 1: XNAT Server Configuration (`larmor`)
*All commands in this section must be executed on the Ubuntu XNAT server.*

**Step 1: Install NFS Services**
Install the necessary kernel server and port mapper packages:
```bash
sudo apt update
sudo apt install nfs-kernel-server rpcbind -y
```

**Step 2: Enable and Start Services**
Ensure the services start automatically on system boot:
```bash
sudo systemctl enable rpcbind nfs-kernel-server
sudo systemctl start rpcbind nfs-kernel-server
```

**Step 3: Configure the Firewall (UFW)**
If the Uncomplicated Firewall (UFW) is active, allow traffic from the internal subnet to the NFS and rpcbind ports. *(Note: If `sudo ufw status` returns inactive, you can skip this).*
```bash
sudo ufw allow from 10.85.63.0/24 to any port nfs
sudo ufw allow from 10.85.63.0/24 to any port 111
sudo ufw reload
```

**Step 4: Configure the NFS Export**
Define which directory to share and who can access it. Add the export rule to `/etc/exports`:
```bash
# Open the file in a text editor
sudo nano /etc/exports
```
Add the following line to the bottom of the file (replace `LIN2_IP` with the specific IP address `lin2` used to connect):
```text
# /data/xnat/archive LIN2_IP(ro,sync,no_subtree_check)
# /data/xnat/archive *(ro,sync,no_subtree_check)
/data/xnat/archive *(ro,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000)
```
*(Note: `ro` enforces read-only access. `sync` ensures changes are written to disk before replying to requests. `no_subtree_check` improves reliability.)*



**Step 5: Apply the Export Table**
Reload the NFS server to apply the new configuration:
```bash
sudo exportfs -arv
```


**Step 6: Fix Archive Directory Permissions

```bash
# Open read and execute (for directory traversal) permissions so squashed NFS users can view the data:
sudo chmod -R a+rX /data/xnat/archive

```

---

## Phase 2: Analysis Server Configuration (`lin2`)
*All commands in this section must be executed on the client analysis server.*

**Step 1: Verify Connectivity**
Test if the client can see the exported archive from the XNAT server:
```bash
showmount -e 10.85.63.95
```
*(Expected output: `/data/xnat/archive` listed with the allowed IP/subnet.)*

**Step 2: Create the Mount Point**
Create the local directory where the XNAT archive will be accessed:
```bash
sudo mkdir -p /mnt/xnat
```

**Step 3: Execute the Read-Only Mount**
Mount the network drive. The `-o ro` flag is a critical failsafe.
```bash
#sudo mount -t nfs -o ro 10.85.63.95:/data/xnat/archive /mnt/xnat
sudo mount -t nfs -o ro,nfsvers=3 10.85.63.95:/data/xnat/archive /mnt/xnat

```

**Step 4: Make the Mount Permanent (fstab)**
To ensure the connection survives a system reboot and your automated analysis pipelines are not disrupted:
```bash
sudo nano /etc/fstab
```
Add this exact line to the very bottom:
```text
#10.85.63.95:/data/xnat/archive    /mnt/xnat    nfs    ro,defaults    0 0
10.85.63.95:/data/xnat/archive    /mnt/xnat    nfs    ro,nfsvers=3,defaults    0 0
```