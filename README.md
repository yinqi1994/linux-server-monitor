<img width="2560" height="1271" alt="image" src="https://github.com/user-attachments/assets/e5d9d187-f2e1-4ebb-8bb4-f10de2601154" /># Linux 服务器监控与运维管理面板

一个基于 **JDK 1.8** 的轻量级 Linux 服务器监控与运维管理 Web 程序。单 JAR 启动，零第三方依赖，内置嵌入式 HTTP 服务，可在 `x86_64` 与 `aarch64` / `armv7l` 架构的 Linux 主机上运行。

> 本仓库发布的是编译后的可执行 JAR（`linux-server-monitor-1.0.0.jar`），不包含源码。

## 功能

- **总览**：CPU、内存、磁盘、系统负载、架构与内核信息；实时网络流量；Top 进程；安全风险提示。
- **历史监控**：每 5 秒采样并落盘到 `data/metrics_history.csv`，支持 15 分钟至 7 天/自定义区间，查看负载、CPU、内存、磁盘 IO、网络 IO（可按网卡过滤）趋势，以及保留天数配置与记录清空。
- **存储分析**：分区容量、剩余空间、使用率、Inode 使用率、`lsblk` 块设备信息。
- **文件管理**：目录浏览、搜索、新建/重命名/移动/复制/删除、权限修改、文本编辑、压缩/解压、上传下载；内置系统核心目录保护。
- **安全与防火墙**：自动识别 `firewalld` / `ufw` / `iptables`，一键开关防火墙、端口放行/移除，扫描真实监听端口并提示暴露风险，支持进程终止。
- **日志查看**：自动探测 `journalctl`、`dmesg`、`/var/log/*`，按级别与关键词过滤。
- **容器与任务**：Docker 容器列表、启停/重启、日志查看；crontab 查看、新增与删除。
- **终端与网络诊断**：Web 终端命令执行；网络连通性诊断。
- **告警与硬件**：CPU/内存/磁盘/GPU 阈值告警与测试；硬件检测与多机集群轮询。
- **访问控制**：登录鉴权、会话与 API Token、密码修改、审计日志。

## 运行

```bash
# 默认端口 8080；建议使用 sudo，以便读取受保护日志及管理防火墙、系统文件和 Docker
sudo java -jar linux-server-monitor-1.0.0.jar 8080
```

启动后访问 `http://<服务器IP>:8080`。

默认账号：`admin`；默认密码：`admin123`。可通过环境变量 `MONITOR_PASS` 在启动时指定密码，登录后可在页面内修改密码与 API Token。

## 安全提示

- 程序监听 `0.0.0.0`，具备文件管理、命令执行、防火墙与 Docker 操作等高权限能力；**仅在内网或受控环境使用**，不要直接暴露到公网。
- 首次登录后立即修改默认密码和 API Token；程序本身不启用 HTTPS，需要外层反向代理或 SSH 隧道加密。
- 建议以最小必要权限运行，仅在确实需要管理系统资源时使用 `sudo`。

## 环境要求

- JDK 1.8 或更高版本。
- Linux（x86 / ARM）；Docker、防火墙、日志等功能依赖主机上对应的命令与权限。

## 运行截图

<img width="2560" height="1271" alt="image" src="https://github.com/user-attachments/assets/c3cdc11d-f6b5-4e24-bdb9-db4292b29215" />




## 打赏作者

如果这个项目帮到了你，欢迎打赏支持。

| 微信支付 | 支付宝 |
| :---: | :---: |
| ![微信支付](assets/wechat-pay.png) | ![支付宝](assets/alipay-pay.jpg) |
