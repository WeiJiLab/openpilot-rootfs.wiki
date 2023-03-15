# Install openssh-server
如果你用的是飞凌嵌入式官方提供的 rootfs，或者我们自制的 Docker image 提取出的 rootfs，那么它已经安装了 openssh-server，否则你需要想办法把板子连上Internet并安装 openssh-server
> sudo apt install openssh-server

按如下方法启动 ssh-server 功能
> sudo systemctl enable ssh  
  sudo systemctl start ssh

# Check IP settings
OK8MP-C 有两个以太网口，上方的为 eth1，下方的为 eth0。用
> ifconfig

命令确认其中一个网口已配置并启动。如果没有，按如下方法为 OK8MP-C 设置 IP 地址和子网掩码：
> sudo ifconfig eth0 \<ip\> netmask \<mask\>  
  sudo ifconfig eth0 up

# Set up SSH connection
将 PC 和 OK8MP-C 用以太网口连接起来，在 PC 端配置有线网络，使其和 OK8MP-C 处于同一网段内，最后
> ssh lito@\<ip\>

其中 \<ip\> 是 OK8MP-C 的 IP 地址