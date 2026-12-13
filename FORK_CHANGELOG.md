# 本分支版本改动历史

这里记录 [morty6688/Umi-OCR](https://github.com/morty6688/Umi-OCR) 在上游版本基础上做的改动。原项目的版本记录见[上游更新日志](CHANGE_LOG.md)。

## [v2.1.5.1](https://github.com/morty6688/Umi-OCR/releases/tag/v2.1.5.1)（2026-12-14）

### 截图识别

- 右键或按 `Esc` 取消截图时，主窗口保持原来的显示状态。完成截图后，仍按原有设置决定是否弹出主窗口。详见[上游问题 #931](https://github.com/hiroi-sora/Umi-OCR/issues/931)。

### 构建与发布

- 支持在 GitHub Actions 中手动构建 Windows Paddle 便携包，也支持推送版本标签后自动构建并发布。
- 支持显示四段版本号，例如 `2.1.5.1`。前三段沿用上游版本号，第四段表示本分支的修订号。
- 修复了自动发布时无法获取构建产物的问题。

[查看完整代码差异](https://github.com/morty6688/Umi-OCR/compare/83173efc4f4453b41223ea96d63d44534bf0505c...v2.1.5.1)
