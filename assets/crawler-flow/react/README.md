# crawler-flow 统一 React 工作台预览

本次更新对应 crawler-flow main 合并提交 `a988a22277c84485f9f20e6c648255e34fa4c40a`（经过 CI 验证的 PR #4 head：`72c547cbb670555d81ed847c16b1d17702bdbcab`）。全部截图为 Chromium 中渲染的真实构建产物，数据来自隔离的本地合成夹具，未调用生产服务、未执行实际采集；AI 草稿为演示样例而非实际模型输出。

- `dashboard`、`workflow`、`executions`、`execution-error`、`execution-detail`、`execution-results`、`execution-requests`、`safe-trial`、`batch-resume` 九图从此次合并版真实 Vite 构建产物以及隔离测试夹具重新截取，运行列表、详情和请求日志使用项目自身测试的实际浏览器交互。
- 其余八张未涉及变更的功能图保留自 [PR #3 合并版](https://github.com/ClarGrain/crawler-flow/commit/e43e8f8f2c4f13ddb77cf1f4636a26b8fdf9bb8f) 的已验收图库。
- `overview.svg` 为当前架构示意，验证数据来自 [PR #4 最终 CI](https://github.com/ClarGrain/crawler-flow/actions/runs/52905721245)，非运行监控数据。[main 合并 CI](https://github.com/ClarGrain/crawler-flow/actions/runs/52907128775) 同样 5/5 全绿。

安全试跑示例仅显示合成临时数据与硬上限提示，不视为真实执行成功或正式落库；完整策略见项目 [安全试跑说明](https://github.com/ClarGrain/crawler-flow/blob/a988a22277c84485f9f20e6c648255e34fa4c40a/docs/safe-trial.md)。旧版图片保留在上级目录用于历史链接。


## PR #5 实时监控补充

本次新增 `live-monitor.webp` 与 `live-market.webp` 两图，从 PR #5 验证过的合并版 `cdc48dea5c0c7ca57b6ab6f97f003fd58c2638c8`（PR head `f2bc965a295d83556175ecf04ba518c959fb2878`）真实 Vite 构建产物中截取。通用模式使用虚拟设备、人工合成的两次定时批次及空/失败/试跑记录；金融布局使用虚构名称、演示代码和合成价格。浏览器隔离所有外部请求，不包含任何实际股票监控名单、真实行情、用户配置或凭据。所有旧截图保留原文件不改。验证数据来自 [PR #5 最终 CI](https://github.com/ClarGrain/crawler-flow/actions/runs/52908228011)，非运行监控数据。

[PR #5 main 合并 CI](https://github.com/ClarGrain/crawler-flow/actions/runs/52910795925) 同样 5/5 全绿。
