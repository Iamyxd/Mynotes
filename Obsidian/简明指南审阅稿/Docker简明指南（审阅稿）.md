---
status: 未审核
---

# Docker 简明指南

**镜像**提供程序和初始文件，**容器**是从镜像创建的实例，有自己的名字、运行状态和可写层。一个镜像可以创建多个容器。停止后再启动同一个容器，它的可写层仍然保留。

| 我想做什么 | 从哪里查 |
| --- | --- |
| 启动服务，从浏览器访问 | [[#运行一个网页\|运行一个网页]] |
| 看容器状态、暂停、重启或删除 | [[#按容器状态选择命令\|按容器状态选择命令]] |
| 在容器里运行命令，再回到宿主机 | [[#进入与离开容器\|进入与离开容器]] |
| 看最近的日志、排查网页打不开 | [[#查看日志与排错\|查看日志与排错]] |

## 运行一个网页

先启动本机的 Docker Engine 或 Docker Desktop。下面用 `nginx:alpine` 镜像启动一个名为 `notes-web` 的容器，需要本机的 8088 端口空闲。`nginx` 是 Docker Hub 上的镜像仓库名，`alpine` 是标签。

```bash
docker run --name notes-web -d -p 127.0.0.1:8088:80 nginx:alpine
docker ps --filter name=notes-web
curl -I http://127.0.0.1:8088/
```

第一行返回容器 ID。第二行的 `STATUS` 应显示 `Up`。第三行应收到 `200 OK`，也可以在浏览器打开 `http://127.0.0.1:8088/` 看欢迎页。

| 参数 | 作用 |
| --- | --- |
| `--name notes-web` | 给容器命名，之后可以按名字操作 |
| `-d` | 在后台运行，终端拿回控制权 |
| `-p 127.0.0.1:8088:80` | 把宿主机回环地址的 8088 端口转发到容器的 80 端口 |
| `-i`、`-t` | 交互练习中会用到。`-i` 保持标准输入打开，`-t` 分配伪终端，常合写为 `-it` |

通用写法是 `docker run [选项] 镜像 [命令及参数]`。它会创建并启动一个**新容器**。按默认策略，本地缺少镜像时会先拉取。要把首次运行拆开，可以依次用 `docker pull` 下载镜像、`docker create` 配置容器、`docker start` 启动。端口映射是在创建时设置的。

## 按容器状态选择命令

先运行 `docker ps -a`。它也列出已停止的容器，`docker ps` 默认只列出运行中的容器。

| 当前情况 | 操作 | 操作后的结果 |
| --- | --- | --- |
| 只想预先创建一个容器 | `docker create --name notes-preview nginx:alpine` | 状态为 `Created`，还没有运行 |
| 已创建，想启动 | `docker start notes-preview` | 启动上一步创建的容器 |
| 正在运行，想暂时冻结进程 | `docker pause notes-web` | 状态显示 `Paused`，用 `docker unpause notes-web` 恢复 |
| 正在运行，想正常停止 | `docker stop notes-web` | 先发送停止信号，超时再强制终止。停止后状态为 `Exited` |
| 已停止，想继续使用 | `docker start notes-web` | 原容器重新运行，继续使用原端口映射和可写层 |
| 进程无响应，需要立即终止 | `docker kill notes-web` | 默认发送 `SIGKILL`，容器随后可再次启动 |
| 已停止，确定用完 | `docker rm notes-web` | 删除这个容器及其可写层，镜像仍可使用 |

**删除前确认容器内需要保留的文件已经另存或挂载到卷中。** `docker rm -f` 可强制删除运行中的容器。想过一会儿接着用这个网页容器，执行 `docker stop notes-web` 即可。用 `--rm` 创建的临时容器会在退出后自动删除。

## 进入与离开容器

**检查正在服务的网页容器**时，用 `exec` 另开一个 shell。`nginx:alpine` 提供 `sh`。

```bash
docker exec -it notes-web sh
```

进入后运行 `pwd` 或 `ls`，输入 `exit` 或在空提示符按 `Ctrl+D` 可回到宿主机。退出的是这次新开的 shell，Nginx 继续运行。

**想接回原来的交互终端**时，用 `attach`。下面另建一个以 shell 为主进程的练习容器。

```bash
docker run --name notes-shell -it nginx:alpine sh
```

1. 在这个 shell 中先按 `Ctrl+P`，再按 `Ctrl+Q`。使用默认快捷键时会脱离终端，主进程继续运行。
2. 回到宿主机后执行 `docker attach notes-shell`，会接回同一个 shell。
3. 这次输入 `exit`，主进程随之结束，容器停止。以后可用 `docker start -ai notes-shell` 再次启动并接入。

## 查看日志与排错

```bash
docker logs --tail 5 notes-web
docker logs --tail 5 -f notes-web
```

第一行看最近五行，第二行还会等待新输出。跟随日志时按 `Ctrl+C` 可结束查看，服务继续运行。

| 现象 | 先检查什么 |
| --- | --- |
| 再次 `run` 时提示名字已被占用 | 用 `docker ps -a` 找到原容器。状态是 `Exited` 或 `Created` 时，用 `docker start notes-web` |
| 创建时提示宿主机端口被占用 | 另选空闲的宿主机端口，如 `127.0.0.1:8089:80`。新建容器时使用空闲的容器名，访问地址也改为 8089 |
| 网页打不开 | 用 `docker ps -a` 看状态。若为 `Exited`，读 `docker logs notes-web`。若为 `Up`，用 `docker port notes-web` 核对端口映射 |
| `pause` 报 `freezer not supported` | Linux 容器的暂停依赖 cgroup 冻结功能。这个报错表示当前环境缺少该能力。若改用 `stop` 再 `start`，应用进程会从头启动 |

[Docker 容器命令](https://docs.docker.com/reference/cli/docker/container/) · [暂停容器](https://docs.docker.com/reference/cli/docker/container/pause/) · [接回终端](https://docs.docker.com/reference/cli/docker/container/attach/) · [[Docker简明指南|对照原笔记]] · [[./README|返回系列索引]]

[[笔记导航|总目录]]
