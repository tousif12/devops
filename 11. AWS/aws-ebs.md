# AWS EBS: Keep in Mind

**EBS (Elastic Block Store)** is a network hard disk for your EC2 instance.
Think of it as a **USB drive plugged into one computer, in one building**.

---

## 1. The Most Important Rule: EBS is NOT Multi-AZ

An EBS volume lives in **one Availability Zone (AZ)** only.

```
Region: us-east-1
├── AZ-A (us-east-1a)
│   ├── EC2 instance   ✅
│   └── EBS volume     ✅  attached, same AZ
│
└── AZ-B (us-east-1b)
    └── EC2 instance   ❌  cannot attach the AZ-A volume
                           ➜ restore from a snapshot instead
```

- If the AZ goes down, the volume is unavailable.
- **Protect it with snapshots.**
- Need storage shared across AZs? Use **EFS**, not EBS.

**Example:** Your web server and its 100 GB volume are in `us-east-1a`. You
want a copy of the server in `us-east-1b`:

```bash
# 1. Take a snapshot (snapshots are stored regionally, not tied to an AZ)
aws ec2 create-snapshot --volume-id vol-0abc123 --description "web data"

# 2. Create a new volume from it in the other AZ
aws ec2 create-volume --snapshot-id snap-0def456 \
  --availability-zone us-east-1b --volume-type gp3
```

To move data to **another Region**, copy the snapshot there first
(`aws ec2 copy-snapshot`).

---

## 2. Attaching

| Rule | Detail |
|---|---|
| One volume → one instance | The normal case |
| One instance → many volumes | e.g. root disk + data disk + logs disk |
| Multi-Attach | **io1/io2 only**, same AZ, Nitro instances, up to 16 |

**Example:** A database server with a root volume (`/dev/xvda`) plus a
separate data volume (`/dev/xvdf`) so data survives OS rebuilds.

---

## 3. Delete on Termination

| Volume | Default when the instance is terminated |
|---|---|
| Root volume | **Deleted** (flag ON) |
| Extra volumes | **Kept** (flag OFF) |

⚠️ Kept volumes that are not attached to anything **still cost money**.

**Example:** You terminate a test instance that had a 500 GB data volume.
The root disk is gone, but the 500 GB volume stays and keeps billing
until you delete it.

```bash
# Find unattached ("available") volumes
aws ec2 describe-volumes --filters Name=status,Values=available
```

---

## 4. Size and Changes

- You can **increase** size. You **cannot shrink** it.
- You can resize while it is running, **then extend the file system** in the OS.
- You must wait **6 hours** between changes to the same volume.

**Example:** Growing a volume from 50 GB to 100 GB:

```bash
aws ec2 modify-volume --volume-id vol-0abc123 --size 100

# Then, inside the instance:
lsblk                          # disk shows 100G, partition still 50G
sudo growpart /dev/nvme0n1 1   # grow partition 1 to fill the disk
sudo xfs_growfs -d /           # XFS (Amazon Linux default)
# or: sudo resize2fs /dev/nvme0n1p1   # ext4 (Ubuntu default)
df -h /                        # now shows 100G
```

Skip the OS step and the disk is 100 GB, but you still only see 50 GB.

---

## 5. Performance

- **Default choice: gp3**, which includes 3,000 IOPS + 125 MB/s at no extra cost.
- A volume restored from a snapshot has a **slow first read** because blocks
  load lazily from S3. Use **FSR (Fast Snapshot Restore)** if you need full
  speed right away.
- The **instance type limits EBS bandwidth** too. A small instance can't use
  a very fast volume to its full speed.
- HDD types (**st1, sc1**) **cannot be boot disks**.

### The 7 volume types you see in the console

| Console name | Type | Boot disk? | Use for |
|---|---|---|---|
| General Purpose SSD | **gp3** ✅ | Yes | **Default.** Almost everything: boot, web apps, dev/test |
| General Purpose SSD | gp2 | Yes | Older version. Speed grows with size. **Switch to gp3** |
| Provisioned IOPS SSD | io1 | Yes | Older high-IOPS type. Prefer io2 |
| Provisioned IOPS SSD | **io2** | Yes | Busy databases (MySQL, Oracle) that need steady high IOPS |
| Cold HDD | sc1 | ❌ No | Rarely used data, archives (cheapest) |
| Throughput Optimized HDD | st1 | ❌ No | Big sequential reads: logs, big data, Kafka |
| Magnetic | standard | Yes | Old previous-generation type. **Don't use for new volumes** |

**How to pick, in one line each:**
- Not sure? → **gp3**
- Database that needs very fast, steady disk? → **io2**
- Lots of large files read in order, cheaply? → **st1**
- Stored and almost never read? → **sc1**

**Example:** a web server uses a 20 GB **gp3** root disk, its MySQL data sits
on a 200 GB **io2** volume, and old log archives go on an **sc1** volume.

---

## 6. Encryption

- Turn on **encryption by default** in each Region (it's a per-Region setting).
- You **can't encrypt an existing volume directly**. Instead:
  1. Snapshot it
  2. Copy the snapshot **with encryption on**
  3. Create a new volume from the encrypted copy
- To **share** an encrypted snapshot with another account, it must use a
  **customer managed KMS key** (the default `aws/ebs` key can't be shared).

```bash
aws ec2 enable-ebs-encryption-by-default --region us-east-1
```

---

## 7. Backups and Cost

- Snapshots are **not automatic**. Schedule them with **DLM (Data Lifecycle
  Manager)** or **AWS Backup**.
- You pay for **provisioned size**, not used size. A 1 TB volume holding
  10 GB of data is billed as 1 TB.
- Switch **gp2 → gp3**: about **20% cheaper** with the same or better
  performance, and no downtime.
- Archive or delete old snapshots.

**Example:** A DLM policy that snapshots every volume tagged `Backup=daily`
every 24 hours and keeps the last 7 copies.

---

## 8. Hands-on: Linux Commands for EBS

### See your disks

```bash
lsblk                  # tree of all disks + partitions + mount points (easiest view)
sudo fdisk -l          # every attached disk with size and partition table
df -h                  # mounted file systems and how full they are
sudo blkid             # UUID and file system type of each partition
sudo file -s /dev/nvme1n1   # "data" = empty disk, no file system yet
```

Example `lsblk` output:

```
NAME          SIZE TYPE MOUNTPOINT
nvme0n1        20G disk
└─nvme0n1p1    20G part /          <- root volume
nvme1n1       100G disk            <- new EBS volume, not formatted or mounted
```

> **Device names on Nitro instances:** you attach as `/dev/sdf` in the console,
> but Linux shows it as `/dev/nvme1n1`. To find which disk is which volume:
>
> ```bash
> ls -l /dev/disk/by-id/ | grep Elastic_Block_Store
> # nvme-Amazon_Elastic_Block_Store_vol0abc123 -> ../../nvme1n1
> ```

### Full example: add a new 100 GB data disk

```bash
# 1. Create and attach (from your laptop / CloudShell)
aws ec2 create-volume --size 100 --volume-type gp3 \
  --availability-zone us-east-1a --encrypted
aws ec2 attach-volume --volume-id vol-0abc123 \
  --instance-id i-0123456789 --device /dev/sdf

# 2. On the instance: find it
lsblk                                  # shows nvme1n1, 100G, no mountpoint

# 3. Format it (ONLY for a new empty disk, this erases everything!)
sudo mkfs -t xfs /dev/nvme1n1

# 4. Mount it
sudo mkdir /data
sudo mount /dev/nvme1n1 /data
df -h /data                            # check it's there

# 5. Mount automatically after reboot
sudo blkid /dev/nvme1n1                # copy the UUID
echo 'UUID=<your-uuid>  /data  xfs  defaults,nofail  0  2' | sudo tee -a /etc/fstab
sudo umount /data && sudo mount -a     # test fstab before you reboot
```

> Use the **UUID**, not `/dev/nvme1n1`, in `/etc/fstab`, because device names
> can change after reboot. `nofail` lets the instance still boot if the volume
> is missing.

### Safely detach a volume

```bash
sudo umount /data                      # 1. unmount inside Linux first
aws ec2 detach-volume --volume-id vol-0abc123   # 2. then detach in AWS
```

Remove its line from `/etc/fstab` too, if you added one.

### Recover data from a snapshot

Use this when data on `/data` is corrupted or deleted and you want to go
back to a snapshot.

```bash
# 1. See which processes are using /data (shows their PIDs)
sudo lsof /data

# 2. Kill them
sudo kill -9 <PID>
# If mysql comes back right away (systemd restarts it), use instead:
# sudo systemctl stop mysql

# 3. Unmount
sudo umount /data
```

```bash
# 4. Detach the bad volume (keep it until you're sure recovery worked)
aws ec2 detach-volume --volume-id vol-0bad111

# 5. Create a new volume from the snapshot, in the SAME AZ as the instance
aws ec2 create-volume --snapshot-id snap-0good222 \
  --availability-zone us-east-1a --volume-type gp3

# 6. Attach it
aws ec2 attach-volume --volume-id vol-0new333 \
  --instance-id i-0123456789 --device /dev/sdf
```

```bash
# 7. Mount it (do NOT run mkfs, the disk already has your data)
lsblk                       # find the new disk, e.g. nvme1n1
sudo mount /dev/nvme1n1 /data
ls /data                    # check your files are back

# 8. Restart the service that uses the disk
sudo systemctl restart mysql
sudo systemctl status mysql # check it's running
```

> **Update `/etc/fstab`:** a volume restored from a snapshot keeps the same
> UUID as the original, so the fstab line usually still works. Check with
> `sudo blkid` and test with `sudo mount -a`.
>
> **Only need a few files?** Skip steps 1 to 4. Attach the restored volume as
> a second disk, mount it at `/restore`, and copy what you need. For XFS,
> mount it with `sudo mount -o nouuid /dev/nvme2n1 /restore`, because it has
> the same UUID as the disk that is already mounted.
>
> **First reads will be slow**, because data loads from S3 as it is read
> (see Performance). Delete the old bad volume once everything works.

### Quick test of disk speed (optional)

```bash
sudo yum install -y fio    # or: sudo apt install -y fio
sudo fio --name=test --filename=/data/testfile --size=1G \
  --rw=randread --bs=4k --iodepth=32 --runtime=30 --direct=1
# A fresh gp3 should show around 3,000 IOPS
```

---

## Quick Summary

| ✅ Remember |
|---|
| **1 AZ only**: use snapshots to move or protect data |
| **Same AZ as EC2** |
| **gp3 + encrypted** by default |
| **Grow, never shrink** (then extend the file system) |
| **Schedule snapshots** (DLM / AWS Backup) |
| **Delete unused volumes**, because they still cost money |
| **`lsblk` / `fdisk -l`** to see disks, **`umount` before detach**, **UUID in fstab** |
