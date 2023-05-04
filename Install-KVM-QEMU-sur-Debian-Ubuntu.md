
$ sudo apt install qemu-kvm libvirt-bin qemu-utils genisoimage virtinst libvirt-daemon-system-systemd libvirt-daemon-system

$ sudo mkdir -p /var/lib/libvirt/images/base

$ sudo mv {image_base_source}.img /var/lib/libvirt/images/base/ubuntu-16.04.qcow2

$ sudo mkdir /var/lib/libvirt/images/instance-1

$ sudo qemu-img create -f qcow2 -o backing_file=/var/lib/libvirt/images/base/ubuntu-16.04.qcow2 /var/lib/libvirt/images/instance-1/instance-1.qcow2

$ sudo qemu-img info /var/lib/libvirt/images/instance-1/instance-1.qcow2

$ sudo qemu-img resize /var/lib/libvirt/images/instance-1/instance-1.qcow2 5G

>>
cat >meta-data <<EOF
local-hostname: instance-1
EOF
<<
