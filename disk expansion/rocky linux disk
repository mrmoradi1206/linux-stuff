# LVM Disk Expansion and Cleanup Guide (Rocky Linux)

This document summarizes all commands and steps used to safely expand a
Rocky Linux virtual machine disk, resize LVM structures, and clean up
old physical volumes.

------------------------------------------------------------------------

## 1. Inspect Current Disk, LVM, and Filesystem

### List block devices:

``` bash
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINT
```

### View partition table:

``` bash
fdisk -l
```

### View LVM VG/LV layout:

``` bash
vgs
lvs
lvs -a -o +devices
```

### Check filesystem usage:

``` bash
df -h
```

------------------------------------------------------------------------

## 2. Rescan the Disk After vCenter Extension

### Tell the kernel to rescan:

``` bash
echo 1 > /sys/class/block/sda/device/rescan
```

### Verify:

``` bash
fdisk -l
dmesg | tail -n 20
```

------------------------------------------------------------------------

## 3. Resize the Last Partition (`/dev/sda4`)

Use `fdisk` to delete and recreate `sda4` with the exact same start
sector but expanded end sector.

### Open fdisk:

``` bash
fdisk /dev/sda
```

### Inside fdisk sequence:

1.  Delete the old partition:

```{=html}
<!-- -->
```
    d
    4

2.  Create a new primary partition:

```{=html}
<!-- -->
```
    n
    p
    4

3.  Set the first sector (must match old sda4):

```{=html}
<!-- -->
```
    52428800

4.  Press ENTER for the last sector to use full disk.

5.  When asked about LVM signature:

```{=html}
<!-- -->
```
    n

6.  Set partition type to Linux LVM:

```{=html}
<!-- -->
```
    t
    4
    8e

7.  Write changes:

```{=html}
<!-- -->
```
    w

### Reload partition table:

``` bash
partprobe /dev/sda
```

------------------------------------------------------------------------

## 4. Resize the Physical Volume on `/dev/sda4`

``` bash
pvresize /dev/sda4
pvs
vgs
```

------------------------------------------------------------------------

## 5. Move Data Between PVs (`pvmove`)

### Move all extents from old PVs to the new large PV:

``` bash
pvmove /dev/sda2 /dev/sda4
pvmove /dev/sda3 /dev/sda4
```

### Check PV details:

``` bash
pvdisplay /dev/sda3
```

------------------------------------------------------------------------

## 6. Remove Old PVs From the VG

Once PVs have zero allocated extents:

``` bash
vgreduce vg_tft /dev/sda2
pvremove /dev/sda2

vgreduce vg_tft /dev/sda3
pvremove /dev/sda3
```

Now the VG contains only `/dev/sda4`.

------------------------------------------------------------------------

## 7. Extend `lv_root` to Use All Free Space

``` bash
lvextend -l +100%FREE /dev/vg_tft/lv_root
```

------------------------------------------------------------------------

## 8. Grow the XFS Filesystem

``` bash
xfs_growfs /
```

------------------------------------------------------------------------

## 9. Verification

``` bash
df -h
lsblk
pvs
vgs
lvs -a -o +devices
```

Expected final layout:

-   `/dev/sda4` = only PV in VG\
-   `lv_root` ≈ 64G\
-   Clean single-PV LVM structure

------------------------------------------------------------------------

## Notes

-   All operations were performed **online**, without downtime.
-   `pvmove` ensures safe data migration across PVs.
-   Deleting and recreating the last LVM partition is safe as long as
    the **start sector remains identical**.

------------------------------------------------------------------------

## Author Notes

This README is generated based on the exact commands used in your
successful disk expansion and LVM cleanup process.
