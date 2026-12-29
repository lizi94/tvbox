# tvbox

收集自互联网的 TVBox / FongMi 多仓接口，仅保留 kstore 系列线路，按「配置 + spider 依赖」并发压测耗时排优先级。

| 项 | 值 |
|---|---|
| 订阅地址 | `https://raw.githubusercontent.com/lizi94/tvbox/main/tvbox.json` |
| 国内加速 | `https://gh-proxy.com/https://raw.githubusercontent.com/lizi94/tvbox/main/tvbox.json` |
| 线路数 | 9 条（仅 kstore，已去重、标准化命名） |
| 客户端 | FongMi/TV 及衍生（多仓 `urls` 协议） |

> **国内加速**：订阅地址可用上表的 gh-proxy 加速链接；gh-proxy 存在缓存滞后，若未及时看到更新可清客户端缓存或改用直连 raw。

## 一、怎么用

1. 打开 设置 → 点播 → 配置地址，粘贴上面的**订阅地址**，确定。
2. 本文件是多仓格式：客户端会**自动载入第一条（XW单仓）**，其余 8 条同时注册进配置列表，   可在 设置 → 点播 → 配置 里随时切换，不用重新粘贴地址。
3. 首次载入会下载对应的 `spider.jar`（22 KB – 3.6 MB 不等），慢一两秒属正常。

> FongMi 的 depot 解析逻辑（`VodConfig.parseDepot`）是「注册全部 + 载入第一个」，所以**第一条要能立刻出片**。

## 二、线路优先级（压测由快到慢）

压测方法：8 轮 × 5 并发，逐条拉取配置 JSON 与其声明的 `spider` 依赖，按全轮平均耗时（含超时惩罚）升序；成功率高者优先。

| # | 名称 | 地址 | 站点 | 配置+依赖均耗时 | 成功率 |
|---|---|---|---:|---:|---:|
| 1 | XW单仓 | `https://7337.kstore.vip/xw/测试勿传` | 80 | 0.357s | 8/8 |
| 2 | 王二小AI单仓 | `https://9280.kstore.vip/aiwex.json` | 99 | 0.460s | 8/8 |
| 3 | 摸鱼6800单仓 | `https://6800.kstore.vip/fish.json` | 100 | 0.656s | 8/8 |
| 4 | 嗷呜单仓 | `https://9763.kstore.vip/aowu.json` | 88 | 1.007s | 8/8 |
| 5 | 易TV单仓 | `https://15318.kstore.space/easytv.jpg` | 124 | 1.085s | 8/8 |
| 6 | 易单仓 | `https://15889.kstore.space/yi.json` | 152 | 1.668s | 8/8 |
| 7 | 王二小Wex单仓 | `https://9280.kstore.vip/wex.json` | 99 | 2.659s | 7/8 |
| 8 | 王二小单仓 | `https://9280.kstore.vip/newwex.json` | 99 | 2.698s | 7/8 |
| 9 | 王二小AI备单仓 | `https://9280.kstore.space/aiwex.json` | 99 | 2.797s | 7/8 |

## 三、筛选与去重说明

- **仅保留 kstore 域名**：`kstore.vip` / `kstore.space` 共 9 条，其余 19 条非 kstore 链接（含南风镜像、摸鱼 y456y、欧歌、宝盒、小虎斑、肥猫、菜妮丝、CatVod 及各 `.top`/`.xyz` 别名等）已全部删除。
- **重复 URL 去重**：`https://9280.kstore.vip/newwex.json` 在来稿中重复出现，仅保留一条。
- **同源镜像保留作备援**：王二小系列 4 条 `9280.kstore.vip/.space` 地址内容相同（99 站点、共用同一 spider），保留以便线路故障切换；`kstore.vip` 并发压测下偶发卡顿，实测以 `.top`/`.xyz` 别名为更稳备援，但按本次要求已移除。
- **加密配置支持**：易单仓（`15889.kstore.space/yi.json`）为 `2423` AES-128-CBC 加密格式，FongMi `Decoder.verify` 可正常解出。

## 四、免责声明

所有接口均来自互联网公开分享，本仓库仅做可达性整理，不存储、不代理、不修改任何内容。
接口随时可能失效，请自行甄别。请勿用于商业用途或售卖。
