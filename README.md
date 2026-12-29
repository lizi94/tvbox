# tvbox

收集自互联网的 TVBox / FongMi 多仓接口。

| 项 | 值 |
|---|---|
| 订阅地址 | `https://raw.githubusercontent.com/lizi94/tvbox/main/tvbox.json` |
| 国内加速 | `https://gh-proxy.com/https://raw.githubusercontent.com/lizi94/tvbox/main/tvbox.json` |
| 线路数 | 4 条 |
| 客户端 | FongMi/TV 及衍生（多仓 `urls` 协议） |

> **国内加速**：订阅地址可用上表的 gh-proxy 加速链接；南风单仓已切换为腾讯 CNB 镜像（`cnb.cool`），
> 国内直连更快，客户端照常解析。

## 一、怎么用

1. 打开 设置 → 点播 → 配置地址，粘贴上面的**订阅地址**，确定。
2. 本文件是多仓格式：客户端会**自动载入第一条（嗷呜单仓）**，其余 3 条同时注册进配置列表，
   之后可在 设置 → 点播 → 配置 里随时切换，不用重新粘贴地址。
3. 首次载入会下载 `spider.jar`（约 1–3 MB），慢一两秒属正常。

> 说明：FongMi 的 depot 解析逻辑（`VodConfig.parseDepot`）是「注册全部 + 载入第一个」，
> 所以**第一条要能立刻出片**。

## 二、可用线路

| # | 名称 | 地址 |
|---|---|---|
| 1 | 嗷呜单仓 | `https://9763.kstore.vip/aowu.json` |
| 2 | 南风单仓 | `https://cnb.cool/wadxm2026/TVBox/-/git/raw/main/XC.json` |
| 3 | 王二小单仓 | `https://9280.kstore.vip/newwex.json` |
| 4 | 摸鱼单仓 | `http://www.y456y.com` |

## 三、免责声明

所有接口均来自互联网公开分享，本仓库仅做可达性整理，不存储、不代理、不修改任何内容。
接口随时可能失效，请自行甄别。请勿用于商业用途或售卖。
