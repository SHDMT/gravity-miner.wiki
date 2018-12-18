# Gravity Miner使用说明



1. ### 启动初始gravity节点(如果已经启动则忽略此步骤)和挖矿

   1.1 启动节点

   ```bash
   docker-compose up -d 
   ```

   1.2 启动挖矿

   ```bash
   docker exec g1 bash -c "gravity-cli startmining -t 1"
   docker exec g2 bash -c "gravity-cli startmining -t 1"
   docker exec g3 bash -c "gravity-cli startmining -t 1"
   docker exec g4 bash -c "gravity-cli startmining -t 1"
   docker exec g5 bash -c "gravity-cli startmining -t 1"
   docker exec g6 bash -c "gravity-cli startmining -t 1"
   docker exec g7 bash -c "gravity-cli startmining -t 1"
   ```

   参考 https://github.com/SHDMT/gravity/wiki/Gravity%E7%A7%81%E9%93%BE%E6%90%AD%E5%BB%BA%E6%8C%87%E5%8D%97(windows)

2. ### 启动本机gravity(如果GUI钱包已经启动则忽略此步骤)

   2.1 清空本地数据

   ​	检查以下文件夹，如果有，删除以下文件或文件夹，如果没有则新建

   ​	a. C:\Users\当前用户\AppData\Local\gravity\目录下的所有文件

   ​	b. C:\Users\当前用户\AppData\Local\gwallet目录下的所有文件

   2.2 拉取最新的gravity-GUI代码

   ```bash
   git clone git@github.com:SHDMT/gwallet-GUI.git
   ```

   2.3 切换分支

   ```
   cd gwallet-GUI
   git checkout release-0.2
   ```

   2.4 复制config下的config.yaml文件到2.1(a)的gravity目录下，并修改ip地址为本机的ip地址

   ```
   例: LocalIp: '192.168.0.125'
   ```

   2.5 启动gravity

   ​	

   ```bash
   cd bin
   .\gravity.exe 
   ```

3. ### 启动miner服务

   3.1 拉取miner最新镜像

   ```bash
   docker pull shdmt/miner
   ```

   3.2 启动miner的docker容器

   ```
   docker run --name miner -p 3306:3306 -d shdmt/miner
   ```

   3.3 拉取最新的miner代码

   ```
   git clone git@github.com:SHDMT/gravity-miner.git
   ```

   3.4 安装miner

   ```bash
   cd gravity-miner
   cd miner-core
   npm install 
   ```

   3.5 启动miner服务

   ```
   npm start 
   ```

4. 浏览器登录127.0.0.1:8000

   ```bash
   用户名：root 
   密码:  123
   ```

5. 启动挖矿,查看挖矿速度，区块数量以及是否委员会信息

6. 停止挖矿,查看是否在新区快产生后退出委员会成员



1. 其他

   0.1 删除容器： docker rm -f miner

