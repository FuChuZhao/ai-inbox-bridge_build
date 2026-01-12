# ai-inbox-bridge_build

该仓库仅用于存放公开的 GitHub Actions 工作流（`workflow_dispatch` 手动触发），构建私有源码仓库 `FuChuZhao/ai-inbox-bridge` 的 APK。

安全约束（最小暴露）：
- 仅保留 `workflow_dispatch` 触发
- 通过只读 Deploy Key（`SOURCE_REPO_SSH_KEY`）拉取私有源码
- 构建产物以 artifact 形式上传，并设置最短保留期（`retention-days: 1`）

