# v2ray
V2ray多合一脚本，支持VMESS+websocket+TLS+Nginx、VLESS+TCP+XTLS、VLESS+TCP+TLS等组合


脚本支持：
<li>VMESS，即最普通的V2ray服务器，没有伪装，也不是VLESS</li>
<li>VMESS+KCP，传输协议使用mKCP，VPS线路不好时可能有奇效</li>
<li>VMESS+TCP+TLS，带伪装的V2ray，不能过CDN中转</li>
<li>VMESS+WS+TLS，即最通用的V2ray伪装方式，能过CDN中转，推荐使用</li>
<li>VLESS+KCP，传输协议使用mKCP</li>
<li>VLESS+TCP+TLS，通用的VLESS版本，不能过CDN中转，但比VMESS+TCP+TLS方式性能更好</li>
<li>VLESS+WS+TLS，基于websocket的V2ray伪装VLESS版本，能过CDN中转，有过CDN情况下推荐使用</li>
<li>VLESS+TCP+XTLS，目前最强悍的VLESS+XTLS组合，强力推荐使用（但是支持的客户端少一些）</li>
<li>TROJAN</li>
<li>TROJAN+XTLS(推荐)</li>
<br>


# 安装方法

## 前置条件：
1. 一个伪装域名
2. 伪装域名DNS解析指向海外服务器ip（X.X.X.X）



## 执行命令
```
# 安装git，已安装可忽略
yum install -y git

git clone https://github.com/funet8/v2ray.git
cd v2ray
chmod +x install_v2ray_fixed.sh
bash install_v2ray_fixed.sh


# 帮助命令
bash install_v2ray_fixed.sh showInfo    # 看配置与分享链接
bash install_v2ray_fixed.sh showLog     # 看运行日志
systemctl status v2ray                  # v2ray服务状态
systemctl restart v2ray                  # 重启v2ray

```



# 修复版

```
bash <(curl -sL https://raw.githubusercontent.com/funet8/v2ray/refs/heads/main/install_v2ray_fixed.sh)

 V2ray一键脚本，运行之前请确认如下条件已经具备：
  1. 一个伪装域名
  2. 伪装域名DNS解析指向当前服务器ip（X.X.X.X）
  3. 如果/root目录下有 v2ray.pem 和 v2ray.key 证书密钥文件，无需理会条件2
 
 确认满足按y，按其他退出脚本：y

 请输入伪装域名：{你的域名}
 伪装域名(host)：{你的域名}
 
 
```





# 记录

## 2026-12-21 - 修复证书获取报错
```
修复报错：
[Mon Dec 21 06:00:09 PM CST 2026] Installing from online archive.
[Mon Dec 21 06:00:09 PM CST 2026] Downloading https://github.com/acmesh-official/acme.sh/archive/master.tar.gz
[Mon Dec 21 06:00:10 PM CST 2026] Extracting master.tar.gz
[Mon Dec 21 06:00:10 PM CST 2026] Installing to /root/.acme.sh
[Mon Dec 21 06:00:10 PM CST 2026] Installed to /root/.acme.sh/acme.sh
[Mon Dec 21 06:00:10 PM CST 2026] Installing alias to '/root/.bashrc'
[Mon Dec 21 06:00:10 PM CST 2026] Close and reopen your terminal to start using acme.sh
[Mon Dec 21 06:00:10 PM CST 2026] Installing alias to '/root/.cshrc'
[Mon Dec 21 06:00:10 PM CST 2026] Installing alias to '/root/.tcshrc'
[Mon Dec 21 06:00:10 PM CST 2026] Installing cron job
[Mon Dec 21 06:00:10 PM CST 2026] bash has been found. Changing the shebang to use bash as preferred.
[Mon Dec 21 06:00:12 PM CST 2026] OK
[Mon Dec 21 06:00:12 PM CST 2026] Install success!
[Mon Dec 21 06:00:12 PM CST 2026] Already up to date!
[Mon Dec 21 06:00:12 PM CST 2026] Upgrade successful!
[Mon Dec 21 06:00:12 PM CST 2026] Changed default CA to: https://acme-v02.api.letsencrypt.org/directory
[Mon Dec 21 06:00:12 PM CST 2026] --keylength ec-256 is no longer recommended, please use ec-384 instead.
[Mon Dec 21 06:00:12 PM CST 2026] Add '--force' if you really want to use ec-256.
 获取证书失败，请复制上面的红色文字到 https://www.hicairo.com 反馈


```




脚本原作者为网络跳越，网络跳越由于工作原因，停止维护该脚本，目前由ifeng开始维护。维护后的脚本可以在纯ipv6网络环境的主机上使用。使用过程中遇到问题，欢迎进入Tg群组（ https://t.me/HiaiFeng ）交流。

