# tvbox
收集自互联网的 TVBox / FongMi 多仓接口，按「配置 + spider 依赖」并发压测耗时排优先级。
| 项 | 值 |
|---|---|
| 订阅地址 | `https://raw.githubusercontent.com/lizi94/tvbox/main/tvbox.json` |
| 国内加速 | `https://gh-proxy.com/https://raw.githubusercontent.com/lizi94/tvbox/main/tvbox.json` |
| 线路数 | 28 条（已去重、标准化命名） |
| 客户端 | FongMi/TV 及衍生（多仓 `urls` 协议） |

> **国内加速**：订阅地址可用上表的 gh-proxy 加速链接；gh-proxy 存在缓存滞后，若未及时看到更新可清客户端缓存或改用直连 raw。

## 一、怎么用

1. 打开 设置 → 点播 → 配置地址，粘贴上面的**订阅地址**，确定。
2. 本文件是多仓格式：客户端会**自动载入第一条（XW单仓）**，其余 27 条同时注册进配置列表，   可在 设置 → 点播 → 配置 里随时切换，不用重新粘贴地址。
3. 首次载入会下载对应的 `spider.jar`（22 KB – 5.2 MB 不等），慢一两秒属正常。

> FongMi 的 depot 解析逻辑（`VodConfig.parseDepot`）是「注册全部 + 载入第一个」，所以**第一条要能立刻出片**。

## 二、线路优先级（压测由快到慢）

压测方法：8 轮 × 5 并发，逐条拉取配置 JSON 与其声明的 `spider` 依赖，按全轮平均耗时（含超时惩罚）升序；成功率高者优先。全部 28 条配置可解析，15 个 spider 依赖均为 HTTP 200、ZIP/JAR 头合法且 MD5 与声明一致。

| # | 名称 | 地址 | 站点 | 配置+依赖均耗时 | 成功率 |
|---|---|---|---:|---:|---:|
| 1 | XW单仓 | `https://7337.kstore.vip/xw/测试勿传` | 80 | 0.357s | 8/8 |
| 2 | 王二小AI单仓 | `https://9280.kstore.vip/aiwex.json` | 99 | 0.460s | 8/8 |
| 3 | 摸鱼单仓 | `http://www.y456y.com` | 100 | 0.619s | 8/8 |
| 4 | 摸鱼6800单仓 | `https://6800.kstore.vip/fish.json` | 100 | 0.656s | 8/8 |
| 5 | 摸鱼备单仓 | `http://fish.y456y.com` | 100 | 0.727s | 8/8 |
| 6 | 蛋蛋单仓 | `https://700sjro44343.vicp.fun/eggp/0211/tv.json` | 34 | 0.824s | 8/8 |
| 7 | 王二小TV域单仓 | `http://tvbox.王二小放牛娃.top` | 99 | 0.956s | 8/8 |
| 8 | 嗷呜单仓 | `https://9763.kstore.vip/aowu.json` | 88 | 1.007s | 8/8 |
| 9 | 王二小AI域单仓 | `http://ai.xn--4kq62z5rby2qupq9ub.top` | 99 | 1.037s | 8/8 |
| 10 | 王二小新987单仓 | `http://new.999888987.xyz` | 99 | 1.039s | 8/8 |
| 11 | 王二小TV987单仓 | `http://tv.999888987.xyz` | 99 | 1.085s | 8/8 |
| 12 | 易TV单仓 | `https://15318.kstore.space/easytv.jpg` | 124 | 1.085s | 8/8 |
| 13 | 王二小新域单仓 | `http://new.王二小放牛娃.top` | 99 | 1.121s | 8/8 |
| 14 | 王二小新123单仓 | `http://new.999888123.xyz` | 99 | 1.450s | 8/8 |
| 15 | 极客小盒单仓 | `https://gh-proxy.org/https://raw.githubusercontent.com/ph7368/ok/main/极客小盒.json` | 42 | 1.530s | 8/8 |
| 16 | 王二小TV123单仓 | `http://tv.999888123.xyz` | 99 | 1.583s | 8/8 |
| 17 | 易单仓 | `https://15889.kstore.space/yi.json` | 152 | 1.668s | 8/8 |
| 18 | 南风镜像单仓 | `https://gh-proxy.org/https://raw.githubusercontent.com/yoursmile66/TVBox/main/XC.json` | 101 | 2.391s | 8/8 |
| 19 | CatVod单仓 | `https://gh-proxy.org/https://raw.githubusercontent.com/ggrrttyyiii/CatVodSpider/refs/heads/main/json/demo.json` | 47 | 2.546s | 8/8 |
| 20 | 肥猫单仓 | `http://肥猫.net/` | 43 | 2.638s | 8/8 |
| 21 | CatVod备单仓 | `https://gh.dpik.top/https://raw.githubusercontent.com/ggrrttyyiii/CatVodSpider/refs/heads/main/json/demo.json` | 47 | 3.943s | 8/8 |
| 22 | 小虎斑单仓 | `http://hb.小虎斑.site:25252/仅供测试` | 165 | 4.662s | 8/8 |
| 23 | 宝盒单仓 | `http://宝盒接口.top` | 70 | 5.177s | 8/8 |
| 24 | 菜妮丝单仓 | `https://tv.xn--yhqu5zs87a.top` | 37 | 7.442s | 8/8 |
| 25 | 欧歌单仓 | `http://play.iptv365.org/欧歌/api.json` | 106 | 11.585s | 8/8 |
| 26 | 王二小Wex单仓 | `https://9280.kstore.vip/wex.json` | 99 | 2.659s | 7/8 |
| 27 | 王二小单仓 | `https://9280.kstore.vip/newwex.json` | 99 | 2.698s | 7/8 |
| 28 | 王二小AI备单仓 | `https://9280.kstore.space/aiwex.json` | 99 | 2.797s | 7/8 |

## 三、去重与剔除说明

- **重复 URL 去重**：`https://15889.kstore.space/yi.json`、`https://9280.kstore.vip/newwex.json` 在来稿中各出现两次，仅保留一条。
- **同域编码去重**：`http://tvbox.xn--4kq62z5rby2qupq9ub.top` 与 `http://tvbox.王二小放牛娃.top` 为同一地址（Punycode/Unicode），仅保留 Unicode 形式。
- **旧南风单仓已删除**：原 `https://cnb.cool/wadxm2026/TVBox/-/git/raw/main/XC.json` 移除；新列表中的 `https://gh-proxy.org/.../yoursmile66/TVBox/main/XC.json` 以「南风镜像单仓」收录。
- **同源镜像保留作备援**：12 条王二小系列地址、3 条摸鱼系列地址、2 条 CatVod 镜像内容相同，但属不同域名/线路，保留以便故障切换。
- **非配置接口剔除**：`https://jihulab.com/ymz1231/xymz/-/raw/main/ymshaoer`（返回 PNG）、`http://www.饭太硬.net/tv`（返回 JPEG）不是可解析的单仓配置，未纳入。
- **加密配置支持**：小虎斑、易单仓、南风镜像为 `2423` AES-128-CBC 加密格式，FongMi `Decoder.verify` 可正常解出。

## 四、免责声明

所有接口均来自互联网公开分享，本仓库仅做可达性整理，不存储、不代理、不修改任何内容。
接口随时可能失效，请自行甄别。请勿用于商业用途或售卖。
