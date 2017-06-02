- docker 常见命令, 请查看我标签为 docker 的 gist。

- docker 中重要的概念是： **container**, **image**, **registry**。 container 是虚拟的可执行环境，image 是创建 container 的镜像（菜谱）。创建镜像的方式有两种，docker commit 和 docker build。最常用的是写 **Dockerfile**， 然后运行 docker build 创建container。registry 是远程仓库，本地的 images 可以 push 到远程供其他人 pull 到本地使用。

[Dockerfile 怎么写](https://github.com/turnbullpress/dockerbook-code)/DockerFile Command

- FROM
- CMD
- ENTRYPOINT
- ADD
- COPY
- COLUMN






- registry
- port map
- column

- 远程