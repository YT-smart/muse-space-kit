# muse-space-kit

Muse 空间发布工具：让 Muse 把你做好的空间整理成符合「muse-space 规范 v1」的空间包，发布到你自己的 GitHub 公开仓库，再分享到社区平台。

> **最新版已迁到 https://bosiai.xyz/spaces/skill.md ，随 Easy Muse 网站更新。本仓库只作存档，停在 v1.0.6，不再更新。**

本项目是社区作品，与 Meta 无关。

## 怎么用

在社区平台"发布空间"页面复制发布提示词，发给 Muse。提示词长这样：

```
请使用这个发布工具，把我的 Muse 空间发布到 GitHub：
https://bosiai.xyz/spaces/skill.md

空间名称：{空间名称}

先完整阅读上面的文件，再严格按里面的步骤执行；缺信息就停下来问我。
```

Muse 会依次完成：确认空间和 GitHub 连接 → 导出源码并去除敏感信息 → 写介绍和使用教程 → 准备截图 → 写安装说明和清单 → 自检 → 创建仓库并推送。

## 仓库内容

| 文件 | 作用 |
| --- | --- |
| `SKILL.md` | 发布工具 v1.0.6 存档 |
| `schema/muse-space.schema.json` | `muse-space.json` 的格式定义（v1.0.6 存档） |

## 版本

- 发布工具现在由 https://bosiai.xyz/spaces/skill.md 提供，不再打标签。
- 本仓库的 `v1.0.0`–`v1.0.6` 标签保留，旧链接仍可访问。
