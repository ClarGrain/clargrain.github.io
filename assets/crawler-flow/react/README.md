# crawler-flow 统一 React 工作台预览

本目录展示 crawler-flow main 提交 `53ec32e7f9a060489cfec5ffa7175c274d38fb59` 对应前端。全部截图为 Chromium 中渲染的真实 React 构建产物，数据来自隔离的本地合成夹具，未调用生产服务、未执行实际采集；AI 草稿为演示样例而非实际模型输出。

- `dashboard`、`editor`、`executions`、`scheduler`、`tasks`、`workflow` 六图与项目 `docs/images/react/` 中的文件字节完全一致。
- `batch-resume`、`calendar-conflicts`、`data-center`、`platform`、`ai` 五图从同一提交的 Vite 构建产物及扩充的离线测试夹具截取。
- `overview.svg` 为当前架构示意，验证数据来自 [PR #2 最终 CI](https://github.com/ClarGrain/crawler-flow/actions/runs/52878265875)，非运行监控数据。

旧版图片保留在上级目录用于历史链接，主页当前图库不再引用。
