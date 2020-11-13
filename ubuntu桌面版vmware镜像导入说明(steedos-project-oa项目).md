1. 下载vmware
macOS可以安装 [VMware Fusion](https://www.vmware.com/cn/products/fusion/fusion-evaluation.html);
windows可以安装 [Workstation Pro](https://www.vmware.com/go/downloadworkstation-cn)
2. 下载[steedos-project-oa虚拟机镜像](http://server-backups.oss-cn-beijing.aliyuncs.com/vmware-images/steedos-project-oa-trial.zip)，并解压
3. 打开vmware 点击打开虚拟机文件，选择解压后steedos-project-oa-trial文件夹下的ovf文件，并导入
4. 打开vmware 编辑-虚拟网络编辑器，设置桥接模式桥接到当前网卡
5. 启动并登陆进虚拟机，用户名：steedos，密码：huayanyun
6. 桌面右击打开终端进入项目目录启动服务 
- `cd ~/steedos-project-oa`
- `pm2 start server.js`
> 重启服务命令为 `pm2 restart server.js`
7. 执行`ip addr` 查看本机ip，网卡2：ens160下为自动获取的ip
8. 浏览器访问系统 `http://{虚拟机ip}:5080`，创建账户
9. 如需要在虚拟机中开发，应用中已预先安装了vs code编辑工具