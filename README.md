# project1
# 个人主页项目
这是一个简单的个人介绍网页，使用纯 HTML。

运行方式：
1. 直接打开 index.html
2. 使用 docker 方式：构建镜像，启动容器，访问 http://localhost:12312
3. 任务二验证：docker run 成功部署个人主页，端口 12312，访问正常。

## 任务三 Dockerfile 指令说明
1. FROM：指定基础镜像，这里使用 nginx:alpine，用来提供 web 服务。
2. WORKDIR：设置容器内的工作目录。
3. COPY：把本地 index.html 复制到容器 nginx 网页目录 /usr/share/nginx/html/。
4. EXPOSE：声明容器打算使用的端口，仅文档说明，不会自动发布端口。
5. ENV：设置容器内环境变量，用来传递配置信息。
6. CMD：容器启动后默认执行的命令。

静态网页存放路径：nginx 默认静态页面目录 /usr/share/nginx/html。
- EXPOSE 只是声明端口，不会完成端口映射；端口映射需要在 docker run 用 -p 参数。
- 修改本地 index.html 之后，必须重新 docker build 构建镜像，重启容器才会生效（没有挂载的情况下）。
- ENV 可以在 Dockerfile 里定义，也可以启动容器时传入，用于存放配置参数。

## 任务四 镜像版本选型
选型：nginx:alpine
对比说明：
1. nginx:latest：标签不固定，每次拉取可能是新版本，不稳定，不适合作业固定环境。
2. alpine：基于 Alpine 轻量系统，镜像体积小；slim 是 Debian 精简版；bookworm 是 Debian 发行版代号。
3. library/nginx：官方维护镜像；bitnami/nginx：第三方打包维护，配置方式不一样。
选择理由：alpine 体积小、启动快，满足静态网页部署需求，适合本次作业。

## 任务五 Docker Compose 反向代理
1. docker-compose 是容器编排工具，可以用一个配置文件定义多个容器，一条命令统一管理，方便环境迁移。
2. 包含两个服务：web（存放个人主页）、proxy（反向代理）；proxy 设置 ports 对外暴露端口。
3. proxy 通过服务名 web 访问后端页面；web 不需要对外映射端口，在 compose 私有网桥内部通信。
4. compose 默认创建 bridge 网络，同一个网络下服务名可以被 DNS 解析。
5. depends_on 仅控制容器启动先后顺序，不能保证 web 里面 nginx 服务已经就绪。

网页已打开并截图


