# crawler-flow 统一 React 工作台预览

本目录展示 crawler-flow 第三阶段视觉与数据完整性回归，main 合并提交 `e43e8f8f2c4f13ddb77cf1f4636a26b8fdf9bb8f`（经过 CI 验证的 PR #3 head：`bb3b28c9dbe680ffeafe9b9c8258cbe5cbdf1ab7`）。全部截图为 Chromium 中渲染的真实构建产物，数据来自隔离的本地合成夹具，未调用生产服务、未执行实际采集；AI 草稿为演示样例而非实际模型输出。

- `dashboard`、`editor`、`executions`、`scheduler`、`tasks`、`workflow` 六图与合并版本的项目 `docs/images/react/` 中的文件字节完全一致。
- `batch-resume`、`calendar-conflicts`、`data-center`、`platform`、`ai`、`execution-detail`、`execution-requests`、`dialog-guard` 八图从合并版本的真实 Vite 构建产物以及离线测试夹具重新截取，其中详情、请求日志和草稿弹框使用项目自身测试的真实交互。
- `overview.svg` 为当前架构示意，验证数据来自 [PR #3 最终 CI](https://github.com/ClarGrain/crawler-flow/actions/runs/52893248790)，非运行监控数据。[main 合并 CI](https://github.com/ClarGrain/crawler-flow/actions/runs/52894248505) 同样 5/5 全绿。

旧版图片保留在上级目录用于历史链接，主页当前图库不再引用。
