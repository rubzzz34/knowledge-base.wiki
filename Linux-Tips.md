# Purge Cache Mem & Disable Swap & Enable Swap

echo 1 > /proc/sys/vm/drop_caches
swapoff -a && swapon -a

# Extension LVM (Vmware)
- VMWARE: extend HDD 

Linux:
- create /dev/sdb4 (fdisk)
- fdisk change type /dev/sdb4 (type Linux LVM 8e)
- pvcreate /dev/sdb4
- vgextend {nom-vg} /dev/sdb4
- lvextend -l 100%FREE /dev/{vg}/{lv}
- resize2fs /dev/{vg}/{lv} => si ext
- xfs_growfs /dev/{vg}/{lv} => si xfs
