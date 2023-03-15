注：我们的项目仍然非常不完善。以下步骤中有一些完全可以做进 Docker image 中，不需要手动检查。

# 以root的身份登录（密码：lito）
1. 给sudo程序 setuid 权限
   > chmod 4755 /usr/bin/sudo

2. 创建 localhost
   > echo “127.0.0.1  localhost” > /etc/hosts

# 以用户lito的身份登录（密码：lito）
1. 以下内容写入/home/lito/.bashrc：
   > source /etc/profile  
     export LD_LIBRARY_PATH=/data/openpilot/third_party/acados/larch64/lib

2. 让 lito 用户作为 /data 目录的拥有者
   > sudo chown -R lito:lito /data

  （注：在docker build中做这一步无效）

3. （这一步不必做，因为 scons 编译的缓存文件已经不需要了）
   > sudo mv /data/scons_cache /tmp

4. 创建 .comma 目录
   > cd /home/lito  
     mkdir .comma，chmod a+rw .comma

5. 在 openpilot 下创建 prebuilt 目录，不然会启动 scons 构建
   > cd /data/openpilot  
     mkdir prebuilt
   
6. 将 launch_chffrplus.sh 调用 agnos_init 的地方注掉，原因在于 AGNOS 是 commaai 为 comma3 硬件运行 openpilot 定制的操作系统，不适用于 OK8MP-C

# 启动 Openpilot 应用程序
> cd /data/openpilot  
  ./launch_openpilot.sh