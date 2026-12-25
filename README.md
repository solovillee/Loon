# Loon 插件

个人自用的 Loon 插件仓库。部分插件基于各位大佬的上游作品修改，感谢原作者们的无私分享；其余为自制。导入：Loon「插件 → 右上角 + → 从链接导入」粘贴链接，更新在插件页点更新。

| 插件 | 用途 | 导入链接 |
| --- | --- | --- |
| 京东去广告（温和版） | 去开屏、弹窗与广告，保留首页楼层与 Plus 元素 | `https://raw.githubusercontent.com/solovillee/Loon/main/JDPure-lite.plugin` |
| Telegram IP 调度 | 优质 IP 调度，减少 Telegram 转圈 | `https://raw.githubusercontent.com/solovillee/Loon/main/TelegramIP.plugin` |
| 亲邻开门去广告 | 拦截亲邻开门自有广告系统 | `https://raw.githubusercontent.com/solovillee/Loon/main/QinLinAdBlock.plugin` |

## 说明

- **京东去广告（温和版）**：开关在京东「我的 → 设置 → 去广告设置」或 Loon 插件参数里改；装前关掉原版京东去广告防冲突；需 MITM + 屏蔽 QUIC；首次建议清京东缓存。`JDPure-lite.js` 是脚本本体，与插件配置缺一不可。
- **Telegram IP 调度**：纯 Host + Rule，无脚本无 MITM；导入时策略选 Telegram 组；t.me 跳转请用单独的跳转插件；上游 IP 映射更新需手动同步。
- **亲邻开门去广告**：规则自带 REJECT，导入时策略选什么都无所谓；需 MITM。首页物业横幅是业务数据、短视频是微信视频号，均未处理。

## 致谢

- 插件编写与维护：Muse
- 上游作者：[@Hey-sayiwanna](https://github.com/Hey-sayiwanna)、[@chaoscard](https://github.com/chaoscard)、[@sooyaaabo](https://github.com/sooyaaabo)、[@Repcz](https://github.com/Repcz)、[@TomCatXue](https://github.com/TomCatXue)

个人自用，请勿商用；不保证可用性，App 更新后失效属正常现象；如原作者希望下架，请联系删除。
