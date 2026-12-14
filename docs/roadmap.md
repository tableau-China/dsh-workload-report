# Roadmap

> 状态与优先级会随需求变化；已确认在做的事项记录在对应设计文档里。
> 版本规划与取舍讨论见 [roadmap-v2.7-plus.md](./roadmap-v2.7-plus.md)（含档①/档②/官方插件使用矩阵的调研与成本评估）。

## 进行中 / 下一步

| 版本 | 事项 | 设计 |
| --- | --- | --- |
| **2.8.0** | **PNG 一键分享**（替代已移除的 HTML 报告；先验证官方 `ctx.fileActions.save` 与 Host 路由，再做 8 语言） | [roadmap-v2.7-plus.md](./roadmap-v2.7-plus.md) §3.1 |
| **2.8.0** | **周期对比**：本期 vs 上期 Δ 徽标 + 贡献瀑布（`aggregate` 已支持 `from`/`to`，零索引换代） | [roadmap-v2.7-plus.md](./roadmap-v2.7-plus.md) §3.2 |
| **2.8.0** | **子代理谱系**：读 SessionHeader 的 `parentSession`，展示任务派生树（本机 323 个会话里 152 个有值） | [dsh-feature-adoption.html](./dsh-feature-adoption.html) · 档② |

## 已完成

| 版本 | 事项 | 设计 |
| --- | --- | --- |
| **2.7.0** | **工作方式徽章**：KPI 下方一行汇总子代理 / 思考强度 / 多渠道 / 速度覆盖 / AI 画像 / 同步 / 余额；零冷读、不换索引；适配 DSH 0.3.0-rc.1 | [ui-conventions.md](./ui-conventions.md) · [metrics.md](./metrics.md) |
| **2.6.0** | 8 张等宽 KPI + 跟随日期筛选的 sparkline + 日历总结条；移除 HTML 报告 | [metrics.md](./metrics.md) |
| **2.0.0** | 多设备用量合并：机器身份 + 逐会话行载荷 + 四传输 + 按 id 合并 + 设备筛选 + 设备同步入口 | [sync.md](./sync.md) |

## 后期（暂缓）

| 事项 | 说明 | 设计 | 暂缓原因 |
| --- | --- | --- | --- |
| 按模型筛选 | 看板按模型过滤 | models.md §四 | 与「全局组合筛选」一起做，避免两套筛选状态 |
| 客户 / 标签分组 | workspace → client 本地映射 | — | 用户已放弃「给客户看」需求（2026-11-12 决策） |
| 预测 / 趋势外推 | 未来 N 天 / 月度估算 | — | 样本短、季节性弱，与「不编造数字」冲突 |
| 官方插件使用徽章 | 展示启用了哪些 DSH 插件、是否用过 | [dsh-feature-adoption.html](./dsh-feature-adoption.html) | 正式实现不能解析私有日志，需先设计官方接口取数路径 |
