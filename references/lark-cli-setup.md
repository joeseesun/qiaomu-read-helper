# lark-cli 安装与初始化

本 skill 依赖飞书官方 CLI：<https://github.com/larksuite/cli>

如果用户没有安装 `lark-cli`，先完成这一节，不要直接执行飞书文档或评论命令。

## 检查是否已安装

```bash
command -v lark-cli
lark-cli --help
lark-cli config show
```

## 安装

官方推荐 npm 安装：

```bash
npx @larksuite/cli@latest install
```

如需从源码安装，参考官方仓库：

```bash
git clone https://github.com/larksuite/cli.git
cd cli
make install
npx skills add larksuite/cli -y -g
```

源码安装需要 Go v1.23+ 和 Python 3。普通用户优先使用 npm 安装。

## 初始化配置

首次使用需要配置飞书应用：

```bash
lark-cli config init --new
```

如果作为 AI Agent 帮用户初始化，命令可能输出授权 URL。必须把 URL 原样发给用户，不要改写、编码、包成 Markdown 链接或补标点。

## 登录授权

推荐先用常用权限登录：

```bash
lark-cli auth login --recommend
```

对于本 skill 的共读流程，常用到文档和评论权限：

```bash
lark-cli auth login --scope "docs:document.content:read docs:document.comment:read docs:document.comment:create docs:document.comment:update docs:document.comment:write_only docx:document:readonly"
```

如果用户希望减少后续权限打断，可在明确同意后申请全域权限：

```bash
lark-cli auth login --domain all --no-wait --json
```

Agent 模式建议：

```bash
lark-cli auth login --domain all --no-wait --json
# 用户完成授权后：
lark-cli auth login --device-code <DEVICE_CODE>
```

## 验证

```bash
lark-cli auth status
lark-cli docs +create --api-version v2 --help
lark-cli drive file.comments list --help
```

## 常见问题

| 问题 | 原因 | 处理 |
|---|---|---|
| `command not found: lark-cli` | 未安装或 PATH 未生效 | 运行 `npx @larksuite/cli@latest install`，重开终端后再试 |
| `config not found` | 尚未初始化应用配置 | 运行 `lark-cli config init --new` |
| `insufficient permissions` | 缺少具体 scope | 按错误提示运行 `lark-cli auth login --scope "..."` |
| 读得到文档但读不到评论 | 缺少评论读取权限 | 授权 `docs:document.comment:read` |
| 能读评论但不能回复 | 缺少评论创建权限 | 授权 `docs:document.comment:create` |
