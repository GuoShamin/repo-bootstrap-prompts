# 示例请求

下面是一条可以直接发给 agent 的示例：

```text
帮我从零创建并发布一个公开 GitHub 仓库，放到 `/Users/mac233/Desktop/MyProject/` 下。仓库要直接做成 agent-friendly：写好 README、AGENTS.md、必要的安装/校验/打包脚本、About、topics 和 release。默认情况下仓库应优先使用英文；但你要根据项目的真实主要用户群体判断默认语言，如果项目本身明显面向中文用户（例如中文汉化包、中文资料库、中文工具集等），就让 `README.md` 和 `AGENTS.md` 默认用中文，同时提供英文补充版如 `README.en.md`、`AGENTS.en.md`；其他情况默认用英文，并提供中文补充版。README 顶部要显眼写明“你可以将仓库链接复制给你的 agent，其会自动完成一切。”并把仓库链接紧跟在后面做成方便复制的代码块。README 里还要写明撰写者是你自己，并注明你的当前模型是。不要只给建议，直接做完并推到 GitHub。
```
