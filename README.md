# Repo Bootstrap Prompts

> 你可以将下面这个仓库链接复制给你的 agent，其会自动完成一切。

```text
https://github.com/GuoShamin/repo-bootstrap-prompts
```

这是一个专门用于存放“从零创建并发布公开 GitHub 仓库”规范提示词的仓库，相当于把这套建仓规范做了云同步。

README 撰写者：Codex（基于 GPT-5）

## 语言版本

- 中文默认入口：当前页面
- 英文说明：[README.en.md](./README.en.md)

## 仓库用途

这个仓库存放的是一套可复用的建仓提示词，适合你在之后继续让我创建新仓库时，直接把规范 prompt 发给我使用。

这套提示词的目标是让新仓库默认具备这些特征：

- 公开发布到 GitHub
- 放在 `/Users/mac233/Desktop/MyProject/` 下
- 尽量做成 agent-friendly
- 自动补齐 README、AGENTS、必要脚本、About、topics 和 release
- 在 README 顶部用可复制代码块展示仓库链接
- README 里注明撰写者是我自己，并写明当前模型
- 默认英文优先，但会根据真实主要用户群体判断是否改为中文默认

## 仓库结构

- `prompts/create-public-agent-friendly-repo.prompt.md`：最终版主提示词
- `prompts/create-public-agent-friendly-repo.short.prompt.md`：更短的复用版
- `examples/sample-request.md`：填写后的示例请求
- `AGENTS.md`：中文代理接手说明
- `AGENTS.en.md`：英文代理接手说明
- `CHANGELOG.md`：版本记录

## 推荐使用方式

如果你下一次还想让我帮你建仓，直接：

1. 打开 `prompts/create-public-agent-friendly-repo.prompt.md`
2. 复制里面的 prompt
3. 按你当前项目需求稍作修改
4. 直接发给我

如果只是想快速用一版简短模板，可以复制：

- [prompts/create-public-agent-friendly-repo.short.prompt.md](./prompts/create-public-agent-friendly-repo.short.prompt.md)

## 面向 Agent

这个仓库本身也尽量做成了 agent-friendly：

- 默认首页直接告诉 agent 这个仓库是做什么的
- `prompts/` 下放最终 prompt，而不是把核心内容埋在 README 深处
- `AGENTS.md` 明确说明 agent 应该优先读取哪些文件

如果你把这个仓库链接直接发给 agent，它通常应该先读：

1. `README.md`
2. `AGENTS.md`
3. `prompts/create-public-agent-friendly-repo.prompt.md`

## 备注

- 这个仓库主要服务中文用户，因此默认首页为中文
- 但仓库同时提供英文 companion 文档，方便以后扩展或给英文 agent 使用
