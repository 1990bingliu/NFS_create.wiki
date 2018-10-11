# 备忘路径
* 配置nfs服务文件地址`/etc/exports`
* 启动自动挂载的配置文件地址`/etc/fstab`

# 备忘指令
* 重启nfs服务器 `$ sudo  service nfs-kernel-server restart`
* 查看服务器中已声明的可被挂载的文件夹 `$ showmount -e`
* 挂载nfs `$ sudo mount -t nfs 192.168.1.1:/nfs/test /mnt/nfs/test`
* 取消挂载 `$ umount Folder`
* 查看挂载情况 `$ mount | grep nfs`
* 查看fstab文件是否配置正常