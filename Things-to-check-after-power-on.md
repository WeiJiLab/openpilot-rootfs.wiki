注：我们的项目仍然非常不完善。以下步骤中有一些完全可以做进 Docker image 中，不需要手动检查。

# 以root的身份登录（密码：lito）
1. chmod 4755 /usr/bin/sudo
2. echo “127.0.0.1  localhost” > /etc/hosts

# 以用户lito的身份登录（密码：lito）
1. 以下内容写入/home/lito/.bashrc：
   > source /etc/profile

   > export LD_LIBRARY_PATH=/data/openpilot/third_party/acados/larch64/lib
2. sudo chown -R lito:lito /data（在docker build中做这一步无效）
3. sudo mv scons_cache /tmp
4. cd <lito’s home>，mkdir .comma，chmod a+rw .comma
5. cd /data/openpilot，mkdir prebuilt
6. 将 launch_chffrplus.sh 中 agnos_init 注掉

# 启动 Openpilot 应用程序
> cd /data/openpilot

> ./launch_openpilot.sh