# 手机分流订阅(国内直连 / 国外走美国出口)

给 Hiddify(以及任何 Clash / sing-box 系客户端)用的订阅文件。

## 订阅地址

### 方案 1:Clash 格式(Hiddify 支持 Clash 订阅,推荐先试这个)

```
https://raw.githubusercontent.com/jiangwuzheng/phone-proxy-sub/main/sub_clash.yaml
```

### 方案 2:sing-box 格式(Hiddify 的原生内核格式)

```
https://raw.githubusercontent.com/jiangwuzheng/phone-proxy-sub/main/profile_singbox.json
```

## 手机上的操作(4 步)

1. Hiddify → 右上角 **+** → **从剪贴板 / 从 URL 添加**。
2. 粘贴上面任意一条订阅地址,名称填「分流」→ 添加。
3. 点这个新配置激活它;**模式选 VPN (TUN)**。
4. 代理页在 **GLOBAL-OUT** 组里选节点,默认 **US-217**。

## 规则逻辑

| 流量类型 | 走向 |
|---|---|
| 国内域名 / 国内 IP(淘宝、京东、B站…) | **DIRECT 本地直连**,不绕路 |
| Google / YouTube / OpenAI / Anthropic / GitHub | 美国出口 |
| 其余国外 | 美国出口 |

国外出口 = `138.199.35.217`(Google 判定为美国)。

## 节点(GLOBAL-OUT 组内手动选)

| 名称 | 出口 IP | 备注 |
|---|---|---|
| US-217 | 138.199.35.217 | **默认**,实测最稳 |
| US-216 | 138.199.35.216 | 备用 |
| US-212 | 138.199.35.212 | 备用 |
| US-206 | 138.199.35.206 | 备用 |
| US-203 | 138.199.35.203 | 备用 |

五条都实测过:出口 IP 各自固定,**Google 判定全部是美国**(200 无跳转)。

## 目录说明

| 文件 | 用途 |
|---|---|
| `sub_clash.yaml` | Clash 格式订阅 |
| `profile_singbox.json` | sing-box 格式订阅(规则集指向本仓库,国内判定更稳) |
| `geosite-cn.srs` / `geoip-cn.srs` | sing-box 版用的国内域名/IP 规则集 |

## 实测(2026-12-10,PC 端跑同一份文件)

```
www.taobao.com   match GeoSite(cn)      using DIRECT
www.jd.com        match GeoSite(cn)      using DIRECT
www.bilibili.com  match GeoSite(cn)      using DIRECT
www.google.com    match GeoSite(google)  using GLOBAL-OUT[US-217]
chatgpt.com       match Match            using GLOBAL-OUT[US-217]
github.com        match DomainSuffix     using GLOBAL-OUT[US-217]
```

全部 200;Google 判定 200 且无跳转 ⇒ 被 Google 认作美国;国外出口 IP = 138.199.35.217。