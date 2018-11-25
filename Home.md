# Project Phalanx Linux-KVM
## KVM Host
* Based on Intel Clear Linux

## KVM Guest
### Linux Guest deployment (high level overview)
0. Create LVM volume with virsh (optional)
1. Configure template
2. Install & Test with the template
3. Convert the template and Define the virtual machine with virsh

### Windows Guest deployment (high level overview)
0. Create LVM volume with virsh (optional)
1. Configure template for initial setup
2. Install & Test with the template
3. Install virtio drivers
4. Configure template for permanent use
5. Convert the template and Define the virtual machine with virsh
