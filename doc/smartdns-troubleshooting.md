# SmartDNS 广告过滤排错记录（RM2100 / Padavan 4.4）

刷机后配置 SmartDNS + anti-AD 广告过滤时踩到的坑，以及每条的成因和解决办法。照着做可以避免重复踩。

## 环境

| 项 | 值 |
|---|---|
| 固件 | `4.4.198.9-100_c142ace`（TurBoTse build，2026-12-24） |
| 设备 | Redmi AC2100（RM2100），MT7621，超频 `0x3B2` = 1200MHz |
| 相关编译项 | `SMARTDNS=y`、`DROPBEAR=y`、`OPENSSH=n`、`SFTP=n`、`ADBYBY=n`、`IPSET=n` |

---

## 1. 开机卡在下载 anti-AD 列表

**现象**

```
ps | grep smartdns
 1633 {smartdns.sh} /bin/sh /usr/bin/smartdns.sh start
 1710 curl -s -o /tmp/sdnsadnew.conf --connect-timeout 10 --retry 3 https://anti-ad.net/anti-ad-for-smartdns.conf
```

两个进程长时间不退出，`/tmp/sdnsadnew.conf` 只有几十 KB 残片，`smartdns` 本体始终没起来。

**成因**

官方源 `anti-ad.net` 在 Cloudflare 后面，国内常见「TCP 连上了、TLS 握手到一半就卡死」：

```
TLSv1.3 (IN), TLS handshake, Server hello (2)
Connection timed out after 10009 milliseconds
```

而 `smartdns.sh` 的下载函数只设了连接超时，**没有总超时**，所以握手后卡住会一直挂着：

```sh
Start_AD () {
    curl -s -o /tmp/sdnsadnew.conf --connect-timeout 10 --retry 3 $(nvram get sdns_adblock_url)
```

它卡在下载，后面的「生成配置 → 起 smartdns → 改 dnsmasq」全都不执行。此时网络本身还是通的（dnsmasq 没被改动），只是没有广告过滤。

**解决：换成不走 Cloudflare 的镜像**

| 源 | 可用性 | 内容 |
|---|---|---|
| `https://anti-ad.net/anti-ad-for-smartdns.conf` | ❌ 国内常卡 TLS | 3,151,727 B / 104,585 行 |
| `https://cdn.jsdelivr.net/gh/privacy-protection-tools/anti-AD@master/anti-ad-smartdns.conf` | ✅ | 同上（内容一致） |
| `https://gcore.jsdelivr.net/gh/privacy-protection-tools/anti-AD@master/anti-ad-smartdns.conf` | ✅ 备用 | 同上 |

在路由器上换源并固化：

```sh
cd /tmp
for u in \
 "https://cdn.jsdelivr.net/gh/privacy-protection-tools/anti-AD@master/anti-ad-smartdns.conf" \
 "https://gcore.jsdelivr.net/gh/privacy-protection-tools/anti-AD@master/anti-ad-smartdns.conf"; do
  echo "== 试 $u"
  curl -4 -sS -o /tmp/ad.conf --connect-timeout 8 --max-time 120 "$u"
  n=$(wc -l < /tmp/ad.conf 2>/dev/null); echo "   行数=${n:-0}"
  if [ "${n:-0}" -gt 50000 ]; then
    nvram set sdns_adblock_url="$u"; nvram commit
    cp /tmp/ad.conf /tmp/anti-ad-for-smartdns.conf
    echo "   ✅ 已选用"; break
  fi
done
```

> 判断下载是否成功看行数：完整列表约 104,585 行（其中 `address` 条目 104,581 条）。
> 下载命令加 `-4` 可避开某些 IPv6 通路问题。

---

## 2. 上游服务器默认含境外条目

出厂默认 7 条上游，其中两条在国内不可用（就是第 1 条里下载卡住的同一批 Cloudflare 地址）：

| 默认条目 | 判断 |
|---|---|
| `1.1.1.1` / tcp | ❌ Cloudflare，国内不通 |
| `https://cloudflare-dns.com/dns-query` | ❌ Cloudflare DoH，国内不通 |
| `223.5.5.5` tcp / udp | ✅ 阿里 |
| `119.29.29.29` udp / tcp | ✅ 腾讯 |
| `https://doh.pub/dns-query` | ✅ 腾讯 DoH |
| `https://dns.alidns.com/dns-query` | ✅ 阿里 DoH |

留着不会让 DNS 挂掉（smartdns 会并发查询取最快），但每次都要空等它们超时，首包变慢。建议关掉：

```sh
nvram set sdnss_enable_x0=0     # 1.1.1.1
nvram set sdnss_enable_x3=0     # cloudflare DoH
nvram commit
```

**注意条数要跟着改。** 列表是按 `sdns_staticnum_x` 循环的，如果尾部留下空行（`sdnss_ip_x` 为空），脚本会执行 `[ "" -eq 1 ]` 并报 `bad number`：

```sh
nvram get sdns_staticnum_x      # 实际有几条就写几
nvram set sdns_staticnum_x=6
nvram commit
```

---

## 3. 生效判据（这些路径容易记错）

| 检查项 | 正确位置 |
|---|---|
| smartdns 生成的配置 | `/etc/storage/smartdns.conf`（进程命令行里 `-c` 指向的就是它） |
| dnsmasq 配置 | `/etc/storage/dnsmasq/dnsmasq.conf`，启动后应出现 `port=0` |
| 日志 | `/tmp/syslog.log`（这个 busybox **没有 `logread`**） |
| 广告列表运行时文件 | `/tmp/anti-ad-for-smartdns.conf` |

`redirect=2` + `sdns_port=53` 时的行为：smartdns 独占 53，dnsmasq 被写入 `port=0`（只留 DHCP），另用 iptables REDIRECT 劫持发往外部 DNS 的 53 流量。所以**不要去找 `server=127.0.0.1#53`**，那是 `redirect=1` 才会写的。

**验证命令**

```sh
ps | grep "[s]martdns"                                   # 要有 /usr/bin/smartdns 本体，不是只有 .sh 壳
grep -nE "^bind|^cache-size|conf-file" /etc/storage/smartdns.conf
grep -c "^address" /tmp/anti-ad-for-smartdns.conf        # 约 104581
nslookup www.baidu.com 127.0.0.1                         # 正常返回 IP
nslookup ad.doubleclick.net 127.0.0.1                    # can't resolve
grep -i smartdns /tmp/syslog.log | tail -10
```

**关于「拦截后的返回值」**：anti-AD 的 smartdns 列表用的是 `address /域名/#` 语法，`#` 表示返回 SOA（当作域名不存在），所以被拦的域名表现是 **`can't resolve` / 无应答**，而不是返回 `0.0.0.0`。

---

## 4. 开机顺序：前 20–60 秒没有 DNS 是正常的

`dnsmasq.conf` 里的 `port=0` 是**持久化**的。开机流程是「先下载列表 → 再启动 smartdns」，所以：

- 重启后 20–60 秒没有 DNS、连不上网 → 正常现象，等 smartdns 起来即恢复
- 如果下载失败或卡住 → **会一直没网**

救急（立刻恢复普通 DNS）：

```sh
/usr/bin/smartdns.sh stop
```

彻底关掉：

```sh
nvram set sdns_enable=0; nvram commit; /usr/bin/smartdns.sh stop
```

想彻底避免「开机下载失败就没网」，可把列表存本地并让 URL 指向文件（需 `/etc/storage` 有 3.2MB 空闲）：

```sh
nvram set sdns_adblock_url="file:///etc/storage/anti-ad.conf"
nvram commit
```

---

## 5. 两个操作坑

**坑一：`kill` 正在跑的 `smartdns.sh` 会连带停掉服务**

杀 `smartdns.sh start` 的壳时，收尾逻辑会执行 stop —— smartdns 本体被杀、dnsmasq 被恢复。要停就用脚本自己：

```sh
/usr/bin/smartdns.sh stop       # 正确
# 不要 kill 正在运行的 smartdns.sh
```

如果要中断一次卡住的启动，**先杀壳、再杀 curl**，否则壳会继续往下跑，把 43KB 的残文件 `cp` 成正式列表，覆盖掉完整的 10 万条：

```sh
kill $(ps | grep "[s]martdns.sh start" | awk '{print $1}') 2>/dev/null
kill $(ps | grep "[s]dnsadnew.conf" | awk '{print $1}') 2>/dev/null
```

**坑二：网页保存会覆盖 `sdns_adblock_url`**

在网页 `高级设置 → SmartDNS` 点「应用本页面设置」时，表单里的旧值会写回 nvram —— 用 SSH 改成 jsDelivr 后，只要在网页上点一次应用，地址就被改回 `anti-ad.net`，下次开机又开始卡。

改地址一律走 nvram；若要进网页改别的设置，先在「其他设置」里把列表地址手工填成 jsDelivr 再点应用。

---

## 6. SFTP 报错：unexpected EOF → 用 SCP

**现象**

```
SFTP 不可用: error receiving version packet from server:
server unexpectedly closed connection: unexpected EOF
```

**成因**：固件没编 SFTP。

```make
# trunk/user/dropbear/Makefile
ifeq ($(CONFIG_FIRMWARE_INCLUDE_SFTP),y)
TARGET_CFLAGS += -DSFTPSERVER_PATH=\"/usr/libexec/sftp-server\"
else
TARGET_CFLAGS += -DSFTPSERVER_PATH=\"/opt/libexec/sftp-server\"   # 默认走这里
endif
```

RM2100 模板是 `CONFIG_FIRMWARE_INCLUDE_SFTP=n`，dropbear 于是去 `/opt/libexec/sftp-server`（Entware 路径）找服务端程序，本机没有 → 客户端请求 sftp 子系统时直接断连。

**替代方案：SCP 是可用的**。dropbear 编成 `dropbearmulti`，`/usr/bin/scp` 有软链：

```sh
scp -O 本地文件 root@10.10.10.10:/etc/storage/      # OpenSSH 9+ 必须加 -O，否则走 SFTP 又会报同样的错
ssh root@10.10.10.10 'cat > /etc/storage/x.conf' < 本地文件    # 纯 shell，最稳
```

图形工具用 WinSCP 并把协议选成 **SCP**（FileZilla 只支持 SFTP，用不了）。
busybox 里没有 `scp` / `tftp` / `ftpget`，但有 `wget`，也可以让路由器自己下载。

**想要真 SFTP**：workflow 的 `plugins` JSON 加 `"sftp": "y"`。构建系统在 `DROPBEAR=y` 且 `SFTP=y` 时会自动把 openssh 编进来（只为产出 `sftp-server` 小二进制，不会替换 dropbear），体积增加很小。

---

## 7. 一键体检脚本

```sh
{
echo "=== 进程";      ps | grep "[s]martdns"
echo "=== 配置";      grep -nE "^bind|^cache-size|conf-file" /etc/storage/smartdns.conf
echo "=== 列表";      grep -c "^address" /tmp/anti-ad-for-smartdns.conf
echo "=== 正常域名";  nslookup www.baidu.com 127.0.0.1
echo "=== 广告域名";  nslookup ad.doubleclick.net 127.0.0.1
echo "=== dnsmasq";   grep -rE "^port=0" /etc/storage/ 2>/dev/null
echo "=== 劫持规则";  iptables -t nat -S PREROUTING 2>/dev/null | grep 53
echo "=== 日志";      grep -i smartdns /tmp/syslog.log | tail -10
} 2>&1 | tee /tmp/smartdns-check.log
```

健康状态：

```
=== 进程
 15671 ... /usr/bin/smartdns -f -c /etc/storage/smartdns.conf
=== 列表
104581
=== 广告域名
nslookup: can't resolve 'ad.doubleclick.net'
=== dnsmasq
/etc/storage/dnsmasq/dnsmasq.conf:port=0
=== 日志
... SmartDNS: 已关闭 DNSmasq 域名解析（DNS）功能...
... SmartDNS: SmartDNS 服务器已启动...
```

---

## 8. 客户端侧注意

路由器拦得住 DNS，拦不住客户端自带的加密 DNS。想让广告过滤生效，需要关掉：

- 浏览器：「安全 DNS / 私人 DNS / DoH」
- 手机：系统设置里的「私人 DNS」设为关闭或自动
- 部分 App 内置 DoH，无法拦截，属正常极限

同域的广告（广告与正文共用一个域名）DNS 层也拦不了，这是 DNS 过滤方案的固有边界。
