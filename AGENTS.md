# 仓库协作规范

## 项目目标

这个仓库的目标不是存代码产品，而是存放“建仓规范提示词”本身，方便长期复用和云同步。

## Agent 快速开始

如果用户把这个仓库链接直接交给 agent，agent 默认应按下面顺序处理：

1. 阅读 `README.md`
2. 阅读本文件
3. 打开 `prompts/create-public-agent-friendly-repo.prompt.md`
4. 如果用户只想快速复用，则改看 `prompts/create-public-agent-friendly-repo.short.prompt.md`

## 关键文件

- `prompts/create-public-agent-friendly-repo.prompt.md`：主提示词
- `prompts/create-public-agent-friendly-repo.short.prompt.md`：短版提示词
- `examples/sample-request.md`：示例请求
- `README.md`：中文默认首页
- `README.en.md`：英文补充首页

## 编辑规则

1. 保持提示词短、清晰、能直接复制使用。
2. 不要把 prompt 写成长篇论文式说明。
3. 如果规范更新，优先同步更新主提示词，再更新短版和示例。
4. 如果新增规则，尽量抽象成可复用原则，而不是只针对单一仓库。
5. README 顶部的仓库链接代码块要保持可复制。

## 推荐工作流

1. 先修改主提示词
2. 再同步短版提示词
3. 如有必要，补充示例请求
4. 更新 `CHANGELOG.md`

## 不要做的事

- 不要把这个仓库变成杂乱的临时笔记仓库
- 不要把 prompt 写成过长、难复制、难复用的格式
- 不要删除主提示词文件
