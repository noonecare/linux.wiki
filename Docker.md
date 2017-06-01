https://github.com/turnbullpress/dockerbook-code

# container
## 虚拟的可执行环境
## 从 image 中创建 container
```shell
# 从 ubuntu image 创建名为  bob_the_container 的镜像，运行镜像，登录这个镜像，登录后立马执行 /bin/bash
sudo docker run --name bob_the_container -i -t ubuntu /bin/bash
```
## 登录到 container
```shell
sudo docker attach bob_the_container
```
exit 会导致 bob_the_container 停止运行
```shell
sudo docker exec bob_the_container
```
exit bob_the_container 依然在运行

## 退出 container
```
exit
```
## 查看当前主机有哪些 container
```shell
# 显示正在运行的 container
docker ps
# 显示所有的 container
docker ps --all
```
## 删除 container
```shell
docker rm bob_the_container
```
# image
## image 就像镜像，从镜像中可以制造出统一的执行环境
## 创建镜像
### commit

### docker file

## 搜索镜像
```shell
docker search 
```
## 查看镜像
- registry
- port map
- column

- 远程