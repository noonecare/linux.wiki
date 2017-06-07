- docker 常见命令, 请查看我标签为 docker 的 gist。

- docker 中重要的概念是： **container**, **image**, **registry**。 container 是虚拟的可执行环境，image 是创建 container 的镜像（菜谱）。创建镜像的方式有两种，docker commit 和 docker build。最常用的是写 **Dockerfile**， 然后运行 docker build 创建container。registry 是远程仓库，本地的 images 可以 push 到远程供其他人 pull 到本地使用。

[Dockerfile 怎么写](https://github.com/turnbullpress/dockerbook-code)/DockerFile Command

- FROM
> - 一般是从一个操作系统开始制造执行环境
- USER
- WORKDIR
- RUN
- CMD
- ENTRYPOINT
- ENVIROMENT
- ADD
- COPY
- COLUMN
> - 我举个场景，就是虚拟环境需要使用 Hive 查询一组数据，这组数据在 宿主主机上，如果你再在 docker container 中复制这样一份数据，浪费磁盘又浪费时间。所以你可以把宿主的文件挂载到 docker 虚拟机的指定目录下。这就是 column。
- PROT Mapping


- registry
> - 只要知道 docker pull 是从 registry 向本地下载 images, docker push 是把本地的 images 上传到远程 registry 即可。


最好直接用 pycharm 写 Dockerfile, 有自动补全的功能，大致记一下 Dockerfile 的 instructions 即可。

在使用 docker 时，我遇到这样一个问题，docker 提供 jenkins 服务。但是我只能在当前 container 中访问 jenkins。后来我懂了，是因为我没有开发 docker 的 port（正式 Dockerfile 中 expose 命令做的事儿），开发 port 只能在创建 container 时做，对于已经在运行的 container 你没法改变它开发的 port。