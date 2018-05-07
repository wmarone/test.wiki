Fedora Server 28

1. Get everything up to date
2. Install VIM (because that's how it goes)
3. Add user to kvm and libvirt groups
4. Ensure VM store is accessible to the libvirt group
   * `chmod g+w /vm`
5. Add remote user SSH keys to authorized_keys
6. Enable IOMMU
   * `sudo grubby --args="intel_iommu=on" --update-kernel /boot/vmlinuz-4.16.6-302.fc28.x86_64`

Unclear:
* How to make Network Manager ignore virbr0