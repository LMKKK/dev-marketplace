# dev-marketplace

kkk 的 Claude Code skill 合集，以 [plugin marketplace](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces) 形式分发。

整个仓库是一个名为 `dev-marketplace` 的 marketplace，内置 plugin `go-backend-guide`（位于 `plugins/go-backend-guide/`）。所有 skill 存放在 `plugins/go-backend-guide/skills/` 目录下，一次安装即可全部拥有。

## Plugins

| 名称 | 版本 | 描述 |
| --- | --- | --- |
| [go-backend-guide](plugins/go-backend-guide/) | 0.5.0 | Go 后端开发规范合集。包含 [go-code-style](plugins/go-backend-guide/skills/go-code-style/SKILL.md)：Uber Go 风格（基础规则）+ Go 后端进阶（context 传播 / 防御性编程 / 接口设计 / 设计模式 / 错误处理进阶 / 并发原语 / Go 层 DB 代码），以及 [sql-rule](plugins/go-backend-guide/skills/sql-rule/SKILL.md)：SQL/DB 编码规范 |

> **硬性规则**：每次新增或删除 plugin 后，必须同步更新此表。

## 安装

本 marketplace 托管在 GitHub：<https://github.com/LMKKK/dev-marketplace>

在 Claude Code 中添加并安装：

```
# 从 GitHub 安装（推荐，使用 owner/repo 简写）
/plugin marketplace add LMKKK/dev-marketplace

# 或：使用完整 git URL（SSH 协议或私有仓库时使用）
/plugin marketplace add https://github.com/LMKKK/dev-marketplace.git

# 或：本地开发时直接指向目录
/plugin marketplace add /path/to/dev-marketplace

# 添加后安装本 plugin
/plugin install dev-marketplace@go-backend-guide
```

> 注：GitHub 仓库支持 `owner/repo` 简写；如需 SSH 协议或锁定 ref，使用完整 git URL（见下）。

### 锁定分支 / tag / 提交（可选）

在 git URL 末尾追加 `#<ref>` 即可 pin 到特定分支、tag 或 commit SHA：

```
/plugin marketplace add https://github.com/LMKKK/dev-marketplace.git#main
/plugin marketplace add https://github.com/LMKKK/dev-marketplace.git#v0.1.0
```

### 更新

推送新提交后，用户侧刷新本地缓存：

```
/plugin marketplace update dev-marketplace
```

## 目录结构

```
dev-marketplace/
├── .claude-plugin/
│   └── marketplace.json           # marketplace 注册表（根唯一文件）
├── plugins/
│   └── go-backend-guide/                 # plugin 子目录
│       ├── .claude-plugin/
│       │   └── plugin.json        # plugin 清单
│       └── skills/                       # 所有 skill 存放在这里
│           └── <skill-name>/
│               ├── SKILL.md
│               └── references/           # 长文档/脚本
├── .gitignore
└── README.md
```

## 添加新 skill

1. 在 `plugins/go-backend-guide/skills/` 下新建目录：`plugins/go-backend-guide/skills/<skill-name>/`
2. 创建 `SKILL.md`，至少包含 `description` frontmatter：

   ```markdown
   ---
   name: <skill-name>
   description: 该 skill 的用途和触发场景（决定何时被调用，关键字段）
   ---

   正文：告诉 Claude 如何完成这个 skill 对应的任务。
   ```

3. 如需附加资源（脚本、参考文档），放在同一目录下即可。
4. 可选：在 `plugins/go-backend-guide/.claude-plugin/plugin.json` 中升级 `version`，让已安装用户收到更新提示。
5. 在 README 顶部的 "Plugins" 表中新增一行，填好名称与一句摘要。

## 许可证

TBD。
