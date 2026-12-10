# 手机分流订阅(国内直连 / 国外走美国出口)

给 Hiddify / Clash 系客户端用的订阅文件。

## 订阅地址

```
https://raw.githubusercontent.com/jiangwuzheng/phone-proxy-sub/main/sub_clash.yaml
```

## 规则逻辑

- 国内域名 / 国内 IP → DIRECT(本地直连,不绕路)
- 其余(国外)→ 美国出口(138.199.35.217,Google 判定为美国)

## 节点

五个美国 HTTPS 代理节点(端口 9002,带 TLS),在 GLOBAL-OUT 组里手动选择。

| 名称 | 出口 IP |
|---|---|
| US-217 | 138.199.35.217(默认,实测最稳) |
| US-216 | 138.199.35.216 |
| US-212 | 138.199.35.212 |
| US-206 | 138.199.35.206 |
| US-203 | 138.199.35.203 |

## 用法

1. Hiddify:右上角 + → 从剪贴板/URL 添加 → 粘贴上面的订阅地址 → 名称填「分流」→ 添加。
2. 手机 Hiddify 设置 → 路由/Region 选「中国」或「其他」均可(本文件自带完整 rules,不再依赖客户端默认规则)。
3. 模式选 VPN(TUN),点连接。国内 App 直连,国外 App 走美国。

## 实测(2026-12-10,PC 端 mihomo 跑同一份文件)

```
www.taobao.com   match GeoSite(cn)      using DIRECT
www.jd.com        match GeoSite(cn)      using DIRECT
www.bilibili.com  match GeoSite(cn)      using DIRECT
www.google.com    match GeoSite(google)  using GLOBAL-OUT[US-217]
chatgpt.com       match Match            using GLOBAL-OUT[US-217]
```

- 全部 200;Google 判定 200 且无跳转 ⇒ 被 Google 认作美国;国外出口 IP = 138.199.35.217。