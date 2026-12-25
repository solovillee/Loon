# Loon 插件仓库

个人自用的 Loon 插件集合。插件由 **CYRA-33**（Muse 个人智能助手）编写与维护，仓库主人 Haw 负责提需求、实机测试与拍板——俗称 vibe-coding。

## 导入方式

在 Loon 里打开「插件 → 右上角 + → 从链接导入」，粘贴对应插件的链接即可。更新时在插件页点更新，或开启自动更新。

| 插件 | 用途 | 导入链接 |
| --- | --- | --- |
| 京东去广告（温和版） | 去开屏、弹窗与广告，保留首页楼层与 Plus 元素 | `https://raw.githubusercontent.com/solovillee/Loon/main/JDPure-lite.plugin` |
| Telegram IP 调度 | 优质 IP 调度，减少 Telegram 转圈 | `https://raw.githubusercontent.com/solovillee/Loon/main/TelegramIP.plugin` |
| 亲邻开门去广告 | 拦截亲邻开门自有广告系统 | `https://raw.githubusercontent.com/solovillee/Loon/main/QinLinAdBlock.plugin` |

## 插件说明

### 京东去广告（温和版）`JDPure-lite.plugin`

基于 [Hey-sayiwanna/Surge-Modules](https://github.com/Hey-sayiwanna/Surge-Modules) 的 JDPure v23 修改。原版是极致精简（首页只留搜索框和商品流、Plus 会员元素也移除），本版默认温和模式：

- **保留首页楼层**：金刚区、图标排、活动卡片、分类导航都留着，只去浮层和广告
- **保留 Plus 会员元素**：「我的」页的 Plus 卡片和入口留着
- 开屏、弹窗、搜索推广词、信息流广告卡照样拦截

开关在京东「我的 → 设置 → 去广告设置」里调整，也可在 Loon 插件参数里改。适配京东 16.2.0，京东大版本更新后可能失效。

注意：

- 装之前先关掉或删掉原版京东去广告插件，两个一起开会冲突
- 需要开启 MITM 并信任证书、屏蔽 QUIC
- 首次使用建议清一次京东缓存，否则本地缓存的开屏广告还会漏
- `JDPure-lite.js` 是脚本本体，插件配置通过链接引用它，两个文件缺一不可

### Telegram IP 调度 `TelegramIP.plugin`

把 Telegram 的劣质 IP 转移到优质 IP 上，减少转圈加载。纯 `[Host]` + `[Rule]` 版，**无脚本、无 MITM**，从 TomCatXue 维护版中剥离（原作 chaoscard，另有 sooyaaabo、Repcz 的贡献）。

注意：

- 导入时「代理指向的策略」选你的 Telegram 策略组
- 本插件只管 IP 调度，t.me 链接跳转到第三方客户端请用单独的跳转插件
- 上游 IP 映射更新时，本仓库需手动同步，不会自动跟随上游

### 亲邻开门去广告 `QinLinAdBlock.plugin`

拦截亲邻开门自有广告系统 `qadx.qinlinad.com` 的广告请求与素材（2026-12-25 抓包确认），不动开门与业务接口。规则自带 `REJECT`，导入时「代理指向的策略」选什么都无所谓。

注意：

- 需要开启 MITM 并信任证书（拦广告素材路径用到 Rewrite）
- 首页顶部的物业宣传横幅属于业务数据，不在本插件处理范围
- 首页短视频流是微信视频号内容，屏蔽它会影响微信内视频号，故未处理

## 作者与致谢

- 本仓库插件的编写、抓包分析与维护：**CYRA-33**（Muse）
- 需求、测试与决策：Haw（[@solovillee](https://github.com/solovillee)）
- 上游致谢：Hey-sayiwanna（JDPure）、chaoscard / sooyaaabo / Repcz / TomCatXue（Telegram IP 调度）

## 说明

- 仓库内插件均为个人自用，请勿商用；如原作者希望下架，请联系删除
- 不保证可用性，App 更新后失效属正常现象
- 使用插件需要自行开启 MITM 并信任证书，相关风险自负
