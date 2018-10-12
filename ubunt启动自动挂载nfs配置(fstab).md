# 开机启动自动挂载nfs

1. 修改配置fstab `sudo gedit /etc/fstab`
2. 添加自动挂载命令
```
#<设备文件名称> <挂载目录> <文件系统类型> <文件系统参数>       <是否备份>  <开机时自检>
sda1           /        ext4         errors=remount-ro  0          1
UUID=xxx       none     swap         sw                 0          2
/dev/sdc1      /data    ext4         defaults           0          2
```

检测一下配置文件fstab文件是否配置有问题，有问题可能会影响开不了机,有问题会提示
```
mount -a
```
立即生效fstab配置

设备文件名称
  可以是设备文件名称（即/dev/xxx），也可以是设备的label或uuid。建议用设备文件名称

挂载目录
略

文件系统类型
  ubuntu14.04上用的最多的是ext4，对于VirtualBox的共享文件夹，该值为vboxsf

挂载选项
  一般设置为defaults

是否备份
  一般设置为0，即不备份

开机时是否对文件系统进行自检
  一般设置为2。如果不想自检，那就设置为0，挂载点为根目录的设备，设置为1，其它需要自检的设备，设置为2


