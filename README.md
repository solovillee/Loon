# Loon 插件

个人自用的 Loon 插件仓库。部分插件基于各位大佬的上游作品修改，感谢原作者们的无私分享；其余为自制。

导入方式：Loon「插件 → 右上角 + → 从链接导入」粘贴对应链接，更新时在插件页点更新。

| 插件 | 用途 | 导入链接 |
| --- | --- | --- |
| 京东去广告（温和版） | 去开屏、弹窗与广告，保留首页楼层与 Plus 元素 | `https://raw.githubusercontent.com/solovillee/Loon/main/JDPure-lite.plugin` |
| Telegram IP 调度 | 优质 IP 调度，减少 Telegram 转圈 | `https://raw.githubusercontent.com/solovillee/Loon/main/TelegramIP.plugin` |
| 亲邻开门去广告 | 拦截亲邻开门自有广告系统 | `https://raw.githubusercontent.com/solovillee/Loon/main/QinLinAdBlock.plugin` |
| FotMob 去广告 | 拦截 Nimbus 广告与 FotMob 自家推广 | `https://raw.githubusercontent.com/solovillee/Loon/main/FotMobAdBlock.plugin` |
| 豆瓣去广告 | 去开屏与应用内广告 | `https://raw.githubusercontent.com/solovillee/Loon/main/DoubanAdBlock.plugin` |

## 插件说明

### 京东去广告（温和版）`JDPure-lite.plugin`

只去开屏、弹窗与广告，默认保留首页楼层（金刚区、图标排、活动卡片、分类导航）与 Plus 会员元素；开屏、弹窗、搜索推广词、信息流广告卡照样拦截。适配京东 16.2.0，京东大版本更新后可能失效。

注意：

- 开关统一在京东「我的 → 设置 → 去广告设置」里调整（插件参数已去掉，默认值不变；以前在设置页保存过的开关继续沿用）
- 装之前先关掉或删掉原版京东去广告插件，两个一起开会冲突
- 需要开启 MITM 并信任证书、屏蔽 QUIC
- 首次使用建议清一次京东缓存，否则本地缓存的开屏广告还会漏
- `JDPure-lite.js` 是脚本本体，插件配置通过链接引用它，两个文件缺一不可

### Telegram IP 调度 `TelegramIP.plugin`

把 Telegram 的劣质 IP 转移到优质 IP 上，减少转圈加载。纯 `[Host]` + `[Rule]` 版，无脚本、无 MITM。

注意：

- 导入时「代理指向的策略」选你的 Telegram 策略组
- 本插件只管 IP 调度，t.me 链接跳转到第三方客户端请用单独的跳转插件
- 上游 IP 映射更新时，本仓库需手动同步，不会自动跟随上游

### 亲邻开门去广告 `QinLinAdBlock.plugin`

拦截亲邻开门自有广告系统 `qadx.qinlinad.com` 的广告请求与素材（抓包确认），不动开门与业务接口。

注意：

- 规则自带 `REJECT`，导入时「代理指向的策略」选什么都无所谓
- 需要开启 MITM 并信任证书（拦广告素材路径用到 Rewrite）
- 首页顶部的物业宣传横幅属于业务数据，不在本插件处理范围
- 首页短视频流是微信视频号内容，屏蔽它会影响微信内视频号，故未处理

### FotMob 去广告 `FotMobAdBlock.plugin`

拦截 FotMob 的 Nimbus 广告请求与自家 `houseads` 推广位（FotMob+ 推广、关注横幅），不动比赛数据与新闻接口。

注意：

- 规则自带 `REJECT`，导入时「代理指向的策略」选什么都无所谓
- 需要开启 MITM 并信任证书（拦 houseads 接口用到 Rewrite）

### 豆瓣去广告 `DoubanAdBlock.plugin`

开屏广告接口按原结构返回空广告、竞价接口返回无人中标，并拦截第三方广告 SDK 域名（抓包确认），不动业务接口。注意不要对 frodo.douban.com 开 MITM，会导致微信登录与首页推荐失败。

注意：

- 规则自带 `REJECT`，导入时「代理指向的策略」选什么都无所谓
- 需要开启 MITM 并信任证书
- 已缓存到本地的 SDK 广告可能残留空位，过期或重装豆瓣后消失
- 穿山甲等 SDK 域名为全局规则，其他 App 的同类广告也会被拦

## 致谢

- 插件维护：[@solovillee](https://github.com/solovillee)
- 上游作者：[@Hey-sayiwanna](https://github.com/Hey-sayiwanna)、[@chaoscard](https://github.com/chaoscard)、[@sooyaaabo](https://github.com/sooyaaabo)、[@Repcz](https://github.com/Repcz)、[@TomCatXue](https://github.com/TomCatXue)

个人自用，请勿商用；不保证可用性，App 更新后失效属正常现象；如原作者希望下架，请联系删除。
