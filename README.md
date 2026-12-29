# tvbox

收集自互联网的 TVBox / FongMi 多仓接口，仅保留指定 5 条 kstore 线路，按用户指定顺序排列。

| 项 | 值 |
|---|---|
| 订阅地址 | `https://raw.githubusercontent.com/lizi94/tvbox/main/tvbox.json` |
| 国内加速 | `https://gh-proxy.com/https://raw.githubusercontent.com/lizi94/tvbox/main/tvbox.json` |
| 线路数 | 5 条 |
| 客户端 | FongMi/TV 及衍生（多仓 `urls` 协议） |

> **国内加速**：订阅地址可用上表的 gh-proxy 加速链接；gh-proxy 存在缓存滞后，若未及时看到更新可清客户端缓存或改用直连 raw。

## 一、怎么用

1. 打开 设置 → 点播 → 配置地址，粘贴上面的**订阅地址**，确定。
2. 本文件是多仓格式：客户端会**自动载入第一条（王小二单仓）**，其余 4 条同时注册进配置列表，
   可在 设置 → 点播 → 配置 里随时切换，不用重新粘贴地址。
3. 首次载入会下载对应的 `spider.jar`（22 KB – 3.6 MB 不等），慢一两秒属正常。

> FongMi 的 depot 解析逻辑（`VodConfig.parseDepot`）是「注册全部 + 载入第一个」，所以**第一条要能立刻出片**。

## 二、可用线路

| # | 名称 | 地址 | 站点 |
|---|---|---|---:|
| 1 | 王小二单仓 | `https://9280.kstore.vip/newwex.json` | 99 |
| 2 | 摸鱼6800单仓 | `https://6800.kstore.vip/fish.json` | 100 |
| 3 | 嗷呜单仓 | `https://9763.kstore.vip/aowu.json` | 88 |
| 4 | 易单仓 | `https://15889.kstore.space/yi.json` | 152 |
| 5 | 王小二备用单仓 | `https://9280.kstore.vip/aiwex.json` | 99 |

> 王小二单仓与王小二备用单仓为同一份 99 站点配置，属同源备用线路，故按「备用单仓」区分显示。
> 提示：`9280.kstore.vip` 偶发 20 秒级响应卡顿（并发压测约 7/8 成功），若首启加载慢可在配置列表里切到摸鱼6800单仓或嗷呜单仓。

## 三、免责声明

所有接口均来自互联网公开分享，本仓库仅做可达性整理，不存储、不代理、不修改任何内容。
接口随时可能失效，请自行甄别。请勿用于商业用途或售卖。
