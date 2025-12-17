Welcome to the l2tp-vpn-client wiki!

## 所用的包
- strongswan
- xl2tpd
- ppp

## 配置文件位置
- /etc/ipsec.conf
- /etc/ipsec.secrets
- /etc/xl2tpd/xl2tpd.conf
- /etc/ppp/options.l2tpd.client

## 常用命令
```shell
# 启动 xl2tpd
xl2tpd -p /var/run/xl2tpd.pid -c /etc/xl2tpd/xl2tpd.conf -C /var/run/xl2tpd/l2tp-control -D &
# 关闭 xl2tpd
kill "$(cat /var/run/xl2tpd.pid)"
# 启动 ipsec
ipsec start
# 重启 ipsec
ipsec restart
# 连接 L2TP-PSK 要替换为配置文件中的实际值
ipsec up L2TP-PSK
# 连接 VPN_NAME 要替换为配置文件中的实际值
echo "c ${VPN_NAME}" > /var/run/xl2tpd/l2tp-control
```