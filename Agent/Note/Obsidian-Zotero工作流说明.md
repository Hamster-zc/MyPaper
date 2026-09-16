# Obsidian–Zotero 论文阅读工作流

## 一、推荐的分工

- **Zotero**：保存文献条目、PDF、附件、作者与年份等元数据；管理标签、收藏夹和引用。
- **Obsidian**：写论文总结、方法理解、批评、研究启发和后续行动。
- **Zotero Integration**：把 Zotero 中的条目、引用、笔记和 PDF 批注导入 Obsidian。
- **Better BibTeX for Zotero**：为每篇文献生成稳定的 citation key，供 Obsidian 和 LaTeX 等纯文本工具引用。
- **Dataview（可选）**：根据 YAML properties 自动生成文献索引和阅读进度表。

不要把 Zotero 自动导入的批注当成最终总结。批注是阅读材料，Obsidian 中的论文笔记才是经过筛选和整理后的阅读结果。

## 二、建议的目录结构

```text
Agent/                
├─ Note/
│  ├─ 论文阅读笔记模板.md         # 本模板
│  ├─ Obsidian-Zotero工作流说明.md
│  └─ 文献笔记/                   # 一篇论文一份笔记（可选）
└─ ...
```

建议先保持简单：可以暂时把文献笔记直接放在 `Note/` 下，等数量增加后再移动到 `Note/文献笔记/`。

## 三、一次完整的阅读流程

### 1. 发现论文

在浏览器中使用 Zotero Connector 保存论文。保存后检查标题、作者、年份、DOI、版本和 PDF 是否正确。像 arXiv 论文一样有多个版本时，在 Zotero 中保留版本信息。

### 2. 在 Zotero 中整理

为论文加入一个主题 collection 和少量标签，例如 `agent`、`graph`、`memory`。不要一开始建立过多层级。

安装 **Better BibTeX for Zotero**，设置稳定、可读的 citation key，例如 `Liu2025GraphAgent`。一旦论文已经被引用，尽量不要随意改变 citation key。

### 3. 在 Zotero PDF 阅读器中做批注

建议用颜色区分批注用途，而不是区分“重要程度”：

- 黄色：核心定义、方法和结论
- 蓝色：数据、实验和证据
- 红色：疑问、局限和可能的反例
- 绿色：与自己研究直接相关的想法

每个高亮旁边尽量写一句自己的解释，并保留页码。高亮本身很难在几个月后恢复上下文。

### 4. 导入 Obsidian

在 Obsidian 的 Community Plugins 中安装 **Zotero Integration**，再配置 Better BibTeX 的 citation key 和 PDF 批注导入模板。该插件可以把 Zotero 的引用、书目、笔记和 PDF annotations 导入 Markdown。

导入后使用 `Note/论文阅读笔记模板.md`，把自动生成的批注放到“重要证据与页码”或“原始批注”区域，再在“一句话总结”“核心贡献”“我的理解”和“对我的研究有什么用”中重新组织。

### 5. 定期回顾

读完当天完成摘要和行动项；之后在需要写综述、开题或论文时，按项目、标签和关键词检索这些论文笔记。

## 四、Obsidian 中的最小插件组合

1. **Zotero Integration**：导入 Zotero 条目、引用和 PDF 批注。
2. **Dataview**：可选，用来按 properties 生成阅读清单和主题索引。
3. **Templater**：可选，想自动填充日期、文件名或 citation key 时再安装。

先不要一次安装很多插件。Obsidian Community Plugins 运行第三方代码，安装前应确认插件来源、权限和维护状态。

## 五、可选的 Dataview 文献索引

把下面代码放到一个索引页中；如果以后把文献笔记放进 `Note/文献笔记/`，把 `FROM "Note"` 改成 `FROM "Note/文献笔记"`。

```dataview
TABLE status, year, citekey, topics, read-date
FROM "Note"
WHERE type = "literature-note" AND file.name != "论文阅读笔记模板"
SORT year DESC, file.name ASC
```

## 六、推荐的日常最小动作

每篇论文只要求完成四件事：

1. Zotero 中元数据正确、PDF 可打开。
2. Obsidian 中写出一句话总结。
3. 记录三条核心贡献和至少一个局限。
4. 写下这篇论文对当前研究的一个具体启发或待办事项。

这样比追求一次性做出完整、漂亮的长笔记更容易长期坚持。
