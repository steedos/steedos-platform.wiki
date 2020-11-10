1. 下载vmware
macOS可以安装 [VMware Fusion](https://www.vmware.com/cn/products/fusion/fusion-evaluation.html);
windows可以安装 [Workstation Pro](https://www.vmware.com/go/downloadworkstation-cn)
2. 下载[steedos-project-oa虚拟机镜像](http://server-backups.oss-cn-beijing.aliyuncs.com/vmware-images/steedos-project-oa-vmware.zip)，并解压
3. 打开vmware 点击打开虚拟机文件，选择steedos-project-oa-vmware文件夹下的ovf文件，并导入
4. 打开vmware 编辑-虚拟网络编辑器，设置桥接模式桥接到当前网卡
5. 启动并登陆进虚拟机，用户名：steedos，密码：adminhotoa
6. 调整ip：
 - 执行`sudo su`（密码adminhotoa）使用root权限
 - 执行`vi /etc/netplan/50-cloud-init.yaml`
 - 修改 addresses、gateway4、nameserver下的address 并保存
 - 执行 `sudo netplan apply`应用刚才的修改
 - 查看ip地址 `ip addr`  确认ip已修改
7. 浏览器访问系统 `http://{虚拟机ip}:5080`，创建账户
