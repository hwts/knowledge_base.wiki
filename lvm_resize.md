## lvm resize example
```
parted /dev/vda
```
```
(parted) print
```
```
(parted) resizepart 1
```
```
(parted) quit
```
```
pvresize /dev/vda1
```
```
lvextend /dev/vg0/rootfs -l +100%FREE
```
```
resize2fs /dev/mapper/vg0-rootfs
```