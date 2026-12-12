# Proxmox Guest Specs

ตรวจสอบล่าสุด: 2026-12-10

ข้อมูลมาจาก Proxmox (`qm list`, `pct list`, `qm config`, `pct config`) และจากระบบปฏิบัติการภายใน guest (`nproc`, `free -m`, `df -h /`, `ip -4`). รายการทั้งหมดกำลัง `running`.

## QEMU VMs

| VMID | ชื่อ | vCPU | RAM ที่จัดสรร | Disk ที่จัดสรร | LAN IP | ข้อมูลจาก guest |
|---:|---|---:|---:|---:|---|---|
| 101 | Ubuntu-Gateway | 1 | 1,024 MB | 8G | `10.30.30.11/24` | RAM เห็น 961 MB; swap 1,059 MB; `/` ขนาด 6.1G ใช้ 4.6G (79%) |
| 102 | Ubuntu-Runtime | 4 | 8,192 MB | 40G | `10.30.30.12/24` | RAM เห็น 7,941 MB; swap 3,914 MB; `/` ขนาด 38G ใช้ 27G (75%) |
| 103 | Ubuntu-Panel | 2 | 6,144 MB | 50G | `10.30.30.13/24` | RAM เห็น 5,925 MB; swap 2,971 MB; `/` ขนาด 48G ใช้ 22G (48%) |

VM ทั้งสามใช้ CPU model `x86-64-v2-AES`, 1 socket, disk บน `local-lvm` และ network bridge `vmbr0`. Swap ในตารางเป็นค่าที่ guest รายงาน ไม่ใช่ค่า RAM/disk ที่จัดสรรใน Proxmox.

## LXC Containers

| CTID | ชื่อ | vCPU | RAM | Swap | Rootfs ที่จัดสรร | LAN IP | การใช้ `/` ใน guest |
|---:|---|---:|---:|---:|---:|---|---|
| 104 | Ubuntu-Postgresql | 1 | 1,024 MB | 512 MB | 25G | `10.30.30.14/24` | 25G; ใช้ 2.5G (11%) |
| 105 | Ubuntu-Agent | 2 | 2,048 MB | 1,024 MB | 20G | `10.30.30.15/24` | 20G; ใช้ 5.1G (28%) |
| 106 | Ubuntu-Redis | 1 | 512 MB | 512 MB | 8G | `10.30.30.16/24` | 7.8G; ใช้ 865M (12%) |

LXC ทั้งสามเป็น Ubuntu แบบ unprivileged, ตั้ง `onboot=1`, และต่อผ่าน `vmbr0`.

## หมายเหตุ

- `Ubuntu-Runtime` จัดสรร 4 vCPU ตาม Proxmox ปัจจุบัน; เอกสารเดิมระบุ 2 cores.
- CTID 105 ปัจจุบันคือ `Ubuntu-Agent` (2 vCPU, RAM 2 GB, rootfs 20 GB) ไม่ใช่ `Postgresql-Replica` ตามเอกสารเดิม.
- CTID 104 `Ubuntu-Postgresql` จัดสรร RAM 1 GB ตาม Proxmox ปัจจุบัน; เอกสารเดิมระบุ 2 GB.
- ขนาด disk/rootfs ที่ guest เห็นอาจน้อยกว่าค่าจัดสรรเล็กน้อยจาก filesystem overhead. ค่าใช้งานมาจาก snapshot ตอนตรวจและเปลี่ยนแปลงได้.
