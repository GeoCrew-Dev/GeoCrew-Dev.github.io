---
title: 自己架服务器
---

# 自己架服务器

一个组要共用工程，需要一台大家都能连上的服务器。同勘的服务器程序是开源的，单位或组长可以自己架，数据只在自己的服务器上。

这一页写给组长或管服务器的人。详细说明在主仓库的 [`server/README.md`](https://github.com/GeoCrew-Dev/GeoCrew/blob/main/server/README.md)。

> 没有网、没有服务器的野外，组长的手机可以临时当服务器，不用架，见手册里的"局域网工作区"。

## 要准备什么

- 一台 Linux 服务器，组员的手机能连上它（公网 IP、单位内网，或者有域名都行）。
- 防火墙放开服务器用的端口，默认 8080。
- 服务器程序只有一个文件，数据存在一个 SQLite 数据库文件和一个附件目录里，不需要另装数据库。

## 最简单的办法：Docker

服务器上装好 Docker 以后：

```bash
git clone https://github.com/GeoCrew-Dev/GeoCrew.git
cd GeoCrew/server
docker compose up -d
```

还没有发布过服务器版本时，镜像拉不下来，改用 `docker compose up -d --build` 在本机编译。

确认它在运行：

```bash
curl -k https://localhost:8080/api/v1/info
```

看服务器的身份码（组员加入时要核对）：

```bash
docker compose logs geocrew | grep fingerprint
```

日志里 `fingerprint=` 后面那串就是。

数据在 Docker 卷 `geocrew-data` 里。

## 不用 Docker

1. 到[发布页](https://github.com/GeoCrew-Dev/GeoCrew/releases)找以 `server-v` 开头的版本，下载对应系统的程序，比如 `geocrew-server-linux-amd64`，和同一版本的 `SHA256SUMS`。
2. 核对：

   ```bash
   sha256sum -c SHA256SUMS --ignore-missing
   ```

3. 装好并启动：

   ```bash
   chmod +x geocrew-server-linux-amd64
   mv geocrew-server-linux-amd64 /usr/local/bin/geocrew-server
   geocrew-server -addr :8080 -data /var/lib/geocrew
   ```

提供的版本有 Linux（amd64、arm64）、macOS（amd64、arm64）、Windows（amd64），没有 32 位的。长期运行建议用 systemd 托管。

**现在还没有发布过服务器版本**，发布页上暂时下不到，可以用 Docker 的 `--build`，或者自己用 Go 编译（`go build -o geocrew-server ./cmd/geocrew-server`）。

## HTTPS 和服务器身份码

手机只用 HTTPS 连服务器。

- **默认**：服务器第一次启动时自己生成一个证书，放在数据目录的 `tls/` 里，启动日志打印它的身份码（`fingerprint=…`）。手机第一次连时核对这个身份码，以后只认它。不需要域名，也不需要买证书。

  **服务器的地址最好固定下来**（固定的公网 IP、内网 IP，或者域名）。手机上现在没有改服务器地址的地方，地址变了，组员的手机会一直同步不上。（待核实：以后会不会加改地址的功能。）
- **有域名的**：可以在前面放 Caddy 这类反向代理，自动申请证书；服务器改成 `GEOCREW_TLS=off`，再设 `GEOCREW_TRUST_PROXY=true`。
- **已有证书文件的**：设 `GEOCREW_TLS=files`，再用 `GEOCREW_TLS_CERT`、`GEOCREW_TLS_KEY` 指定证书和私钥。

**备份数据目录时，`tls/` 一定要一起备份。** 它丢了，服务器会生成新证书，身份码就变了，所有手机都会提示「服务器的身份码变了」，要重新核对。

## 手机怎么连

组长：

1. 在手机上打开要共享的工程，进「团队」页，点「共享给团队」。
2. 「服务器地址」填 `https://服务器的IP或域名:8080`（用反向代理的，填域名，不用写端口）。
3. 填团队名称、昵称，选团队类型，点「共享」。
4. 核对屏幕上的服务器身份码和日志里的一样，点「和组长给的一样」。

组员：

1. 向组长要服务器地址、邀请码和服务器身份码。
2. 在主页右上角点「加入团队」，填好后点「加入」。
3. 核对服务器身份码。

详细步骤见用户手册的"团队协作"一章。

## 手机连不上服务器时

手机上提示「连不上服务器」时，管服务器的人按顺序查：

1. **服务器在跑吗**：看启动日志有没有报错。用 Docker 的，运行 `docker compose ps`，状态是 `healthy` 才算好。
2. **从手机能不能到服务器**：在出问题的手机的浏览器里打开 `https://服务器地址:8080/healthz`。浏览器会说证书不安全（证书是服务器自己生成的），选"继续访问"，看到 `ok` 就说明网络是通的。这一页上什么都不要填。（待核实：各品牌浏览器的"继续访问"在哪。）
   - 打不开：多半是防火墙或云服务器的安全组没放开 8080 端口（TCP），或者手机和服务器不在一个网里（内网地址只有同一个网络里的手机能到）。
   - 能打开：网络没问题，往下看。
3. **地址填对了吗**：手机上填的要是 `https://` 开头、带端口（用反向代理的不带端口）。已经加入以后服务器换了地址的，手机上现在改不了，见上面"HTTPS 和服务器身份码"里的"服务器的地址最好固定下来"。
4. **提示「服务器的身份码变了，可能不是原来那台服务器，请问组长」**：服务器的 `tls/` 没了或换了，证书重新生成了。从备份里把 `tls/` 拿回来，身份码就变回原来的；拿不回来的，把新身份码（启动日志里的 `fingerprint=…`）告诉组员，让大家核对后确认。
5. **提示「服务器是 x，这台手机是 y。请全组升级到同一版本」**：见下面"版本要一致"。
6. **加入时提示「试得太频繁了，过一分钟再试」**：服务器限制每个地址每分钟加入的次数（`-join-per-minute`，见"常用设置"）。等一分钟再加。一屋子人一起加入时，让大家错开一点。

只有某一个人连不上、别人都好的，先看这个人的手机有没有网、是不是开着省流量或者飞行模式。修改都留在手机上，连上以后会接着同步，不会丢。

## 版本要一致

正式版 1.0 之前，服务器和每个人手机上的同勘要用同一个"主.次"版本，比如 0.3.x 的手机配 0.3.x 的服务器。升级时先升服务器，再让每个人的手机升到同一个版本。版本对不上时，手机团队页会提示「请全组升级到同一版本」。

## 更新服务器

- **Docker**：

  ```bash
  docker compose pull && docker compose up -d
  ```

- **单文件部署**：运行 `geocrew-server -data /var/lib/geocrew admin update apply`。它会下载、核对，先备份数据库并在副本上试升级，失败就不换；新版本启动后一分钟内不正常，会自动换回旧版本。命令行更新后要自己重启服务（比如 `systemctl restart geocrew-server`）。

服务器每天查一次有没有新版本，有就在日志里提示一行，不会自己替换自己。

## 备份

```bash
geocrew-server -data /var/lib/geocrew admin backup /backups/geocrew-$(date +%F).db
```

服务运行时也能备份。附件在数据目录的 `files/` 下，用 `rsync` 之类的工具增量复制。每个团队目录下的 `.uploads/` 是还没传完的附件，不用备份，可以加 `--exclude=.uploads/` 跳过；自动备份现在也会把它复制过去，备份目录里的 `.uploads/` 可以手动删掉。也可以设 `GEOCREW_BACKUP_DIR` 让服务器每天自动备份一份。

## 从备份恢复

1. 停掉服务（比如 `systemctl stop geocrew-server`，或 `docker compose down`）。
2. 把要恢复的那份备份改名为 `geocrew.db`，放回数据目录，替换原来的。
3. 把备份的 `files/` 也放回数据目录。
4. `tls/` 不要动，用原来的，手机才不会提示身份码变了。
5. 启动服务。

自动备份（`GEOCREW_BACKUP_DIR`）的文件名是 `geocrew-年月日-时分秒.db`，用的是世界时（UTC）。用 PostgreSQL 的不走这一套，用 `pg_dump` 备份和恢复。

## 长期运行

- 用 systemd 托管时，建议设 `Restart=on-failure`，服务停了会自己起来。
- 想用"一键更新"的，程序文件所在的目录要让运行服务的用户能写。
- 更新会短暂停服，而且新版本启动后一分钟内出问题会自动换回旧版本，这一分钟里收到的修改会丢。挑没人同步的时候更新。

## 管理页

设 `GEOCREW_ADMIN_ADDR=127.0.0.1:9181` 后，服务器在这个地址另开一个管理页：当前版本、有没有新版本、各团队的组长和成员数、附件占用、磁盘剩余空间和备份情况，还能一键更新。

1. 启动时加上这个设置。令牌用 `GEOCREW_ADMIN_TOKEN` 指定（至少 16 位）；不指定时，服务器在数据目录生成一个 `admin-token` 文件。
2. 在自己电脑上开一个 SSH 隧道：`ssh -L 9181:127.0.0.1:9181 服务器`。
3. 浏览器打开 `http://127.0.0.1:9181`，填令牌。

**管理页能替换服务器程序，只让它听本机，不要通过反向代理放到公网上。**

概览里旧版（协议 v0）的工作组和手机上共享、加入的团队都算在内。

## 管理命令

服务器程序带的 `admin` 命令分两套。`admin workspaces`、`invite`、`role`、`revoke` 这些只管旧版（协议 v0）的工作组；手机上共享、加入的团队用下面几条：

```bash
geocrew-server -data /var/lib/geocrew admin teams                  # 列出团队
geocrew-server -data /var/lib/geocrew admin team-members 5b2e      # 团队现在的成员
geocrew-server -data /var/lib/geocrew admin team-leader 5b2e 9d40  # 把组长转给这个成员
geocrew-server -data /var/lib/geocrew admin team-reopen 5b2e       # 重新打开已解散的团队
```

团队和成员可以只写 ID 的开头几位。组长丢了手机、没来得及在团队页「换手机」时，先 `team-members` 找到要接手的队友，再 `team-leader` 把组长转给这个人。`team-reopen` 打开组长在手机上解散的团队后，组长还是原来那个人，可那台手机已经退出了团队，所以接着用 `team-leader` 把组长转给还在用的队友。`admin backup` 备份的是整个数据库，旧版工作组和团队都在里面。

## 常用设置

命令行参数优先于环境变量。最常用的几个：

| 参数 | 环境变量 | 默认 | 说明 |
|---|---|---|---|
| `-addr` | `GEOCREW_ADDR` | `:8080` | 监听地址 |
| `-data` | `GEOCREW_DATA_DIR` | `./data` | 数据库和附件放哪 |
| `-tls` | `GEOCREW_TLS` | `self` | `self` 自签证书，`files` 用证书文件，`off` 明文（只在反向代理后面用） |
| `-name` | `GEOCREW_NAME` | `GeoCrew Server` | 服务器显示的名字 |
| `-max-upload-mb` | `GEOCREW_MAX_UPLOAD_MB` | `32` | 单个附件最大多少 MB。只管旧版的工作组；手机上的团队一个文件固定最多 1 GB，这个参数管不到 |
| `-disable-create` | `GEOCREW_DISABLE_CREATE` | `false` | 自己的组建好以后打开，别人就不能在你的服务器上建新团队 |
| `-backup-dir` | `GEOCREW_BACKUP_DIR` | 空 | 定时备份放到哪 |
| `-database` | `GEOCREW_DATABASE_URL` | 空 | 想用 PostgreSQL 时填连接地址，一般不用 |
| `-ai-allow-private` | `GEOCREW_AI_ALLOW_PRIVATE` | `false` | 团队的 AI 模型服务在局域网或这台机器上（比如自己跑的模型）时打开，也允许 `http://` 地址。默认只连公网上的 `https://` 地址 |
| `-trust-proxy` | `GEOCREW_TRUST_PROXY` | `false` | 放在反向代理后面时打开，限流才按真正的来源地址算 |
| `-tls-cert`、`-tls-key` | `GEOCREW_TLS_CERT`、`GEOCREW_TLS_KEY` | 空 | `-tls files` 时的证书链和私钥（PEM 文件）。两个都要填，否则服务器不启动 |
| `-backup-every` | `GEOCREW_BACKUP_EVERY` | `24h` | 定时备份隔多久一次，至少 `10m`。只在填了 `-backup-dir` 时有用 |
| `-backup-keep` | `GEOCREW_BACKUP_KEEP` | `7` | 定时备份留最近几份，至少 1 |
| `-log-level` | `GEOCREW_LOG_LEVEL` | `info` | 日志详细程度：`debug`、`info`、`warn`、`error`。查问题时改成 `debug` |
| `-update-check` | `GEOCREW_UPDATE_CHECK` | `true` | 每天查一次有没有新版本，有就写进日志 |
| `-join-per-minute` | `GEOCREW_JOIN_PER_MINUTE` | `10` | 同一个来源地址每分钟最多试几次建团队、加入。手机加入一次要算两次（先看一眼邀请码，再加入），默认的 10 次一分钟大约够 5 个人。一个组在同一个 Wi-Fi 后面一起加入时，有人看到「试得太频繁了，过一分钟再试」时，等一分钟再试，或者调大。网页端登录也算在里面 |
| `-log-format` | `GEOCREW_LOG_FORMAT` | `text` | 日志格式：`text` 给人看，`json` 给日志系统收 |
| `-metrics-addr` | `GEOCREW_METRICS_ADDR` | 空 | 在这个地址（比如 `127.0.0.1:9180`）开 `/metrics` 给监控用。团队数这些现在只数旧版的工作组，和管理页一样 |
| `-push` | `GEOCREW_PUSH` | `true` | 给登记了推送地址的手机发通知（UnifiedPush）。现在只有旧版同勘登记，新版手机上没有推送 |
| `-push-allow-private` | `GEOCREW_PUSH_ALLOW_PRIVATE` | `false` | 允许推送地址在内网、本机或用 http。手机用的推送分发器和服务器在同一个局域网里时才打开；默认只往公网的 https 地址发，免得服务器被拿来探内网。和上一项一样，只对旧版同勘有用 |
| `-version` | 无 | | 打印版本号就退出，更新前后用来确认 |
| `-admin-addr`、`-admin-token` | `GEOCREW_ADMIN_ADDR`、`GEOCREW_ADMIN_TOKEN` | 空 | 管理页的地址和令牌，见上面"管理页" |
| `-update-url` | `GEOCREW_UPDATE_URL` | GitHub 的发布列表 | 查新版本的地址。自己做镜像或改了代码另发布时才改 |
| `-lan-only` | `GEOCREW_LAN_ONLY` | `false` | 只回答本机和局域网地址来的请求。放在只给内网用的机器上时可以打开 |
| `-healthcheck` | 无 | | 看一下某个地址上的服务器活着没有就退出。Docker 镜像自己用它做健康检查，一般不用管 |

全部设置见 [`server/README.md`](https://github.com/GeoCrew-Dev/GeoCrew/blob/main/server/README.md) 的"配置"一节。

## 协议是公开的

手机和服务器之间说的协议写在主仓库的 [`protocol/`](https://github.com/GeoCrew-Dev/GeoCrew/tree/main/protocol) 里，任何人都可以照着写自己的服务器或客户端。
