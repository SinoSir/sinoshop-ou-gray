# SINOSHOP AI Open University · 灰度站（ou.sinoshop.org）

本仓库是 open.sinoshop.org 的**独立灰度部署**，用于《AI 老师功能优化》增量改动的试点验证。

- 正式站：`open.sinoshop.org`（主仓 `SINOSHOP-OPEN/webpage`）
- 灰度站：`ou.sinoshop.org`（本仓 `SINOSHOP-AI-Verification-Hub`）
- 两者内容互不影响：灰度验证通过并经审核后，才同步到正式站。

## 本轮灰度内容

1. FAQ 搜索：实时联想下拉候选（最多 8 条，点击直达答案）、显式【搜索】按钮（兼容回车）、空输入浅灰提示、移除冗余 README 按钮。
2. 移动端语音听读修复：起播严格绑定用户点击手势；修复折叠态朗读文本为空导致的无声问题；播放 / 暂停 / 停止三键可用。
3. 字号：clamp() 弹性放大阅读区，移动端无横向滚动。
4. 前端净化：零 token / 哈希 / 路径；降级提示固定为浅灰小字。
5. 语音输入白名单：仅 FAQ 与学堂主页开放；沙盒与内部数据页强制禁用（听读控件一并隐藏）。

## 自检

```bash
python verify/check_public_workflow_leak.py
python verify/check_public_claim_facts.py
```
