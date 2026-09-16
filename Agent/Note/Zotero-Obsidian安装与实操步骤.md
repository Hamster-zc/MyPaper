# Zotero–Obsidian 安装与实操步骤

这份说明按当前电脑状态编写，目标是先完成一套简单、稳定的论文阅读流程，不要求使用任何特定笔记理论。

## 当前状态

- Zotero：已更新为 9.0.6。
- Obsidian：已安装。
- Obsidian vault：`C:\ZC\论文\Agent`。
- PDF：`read\2507.21407_Graph-Augmented_Large_Language_Model_Agents.pdf`。
- Better BibTeX：安装包已下载到 `setup\zotero-obsidian\zotero-better-bibtex-9.0.55.xpi`。
- Zotero Integration：插件文件已放入当前 vault 的 `.obsidian\plugins\obsidian-zotero-desktop-connector`，但仍需在 Obsidian 中启用。

## 一、安装 Better BibTeX

1. 打开 Zotero。
2. 点击顶部菜单 **Tools → Plugins**。
3. 在插件页面右上角点击齿轮图标。
4. 选择 **Install Plugin From File…**。
5. 选择：

   `C:\ZC\论文\Agent\setup\zotero-obsidian\zotero-better-bibtex-9.0.55.xpi`

6. 确认安装；如果 Zotero 要求重启，点击 **Restart Now**。
7. 重启后进入 **Edit → Settings → Better BibTeX**，能看到 Better BibTeX 设置就说明安装成功。

第一次使用时先保留默认 citation key 设置，不需要马上研究复杂的命名公式。之后只要保证每篇论文的 citation key 稳定即可。

## 二、把工作区打开为 Obsidian vault

1. 打开 Obsidian。
2. 选择 **Open folder as vault**。
3. 选择：

   `C:\ZC\论文\Agent`

4. 进入 **Settings → Community plugins**。
5. 如果仍处于 Restricted mode，选择 **Turn on and reload**。
6. 在已安装插件中找到 **Zotero Integration** 并启用。

如果列表中没有出现它，关闭 Obsidian 后重新打开这个 vault；仍没有出现时，在 Community plugins → Browse 中搜索 `Zotero Integration` 并安装。

## 三、安装浏览器连接器（推荐）

Zotero Connector 用来把网页上的论文条目直接保存到 Zotero。建议从 Zotero 官方下载页安装与你浏览器对应的 Chrome、Edge 或 Firefox Connector。

安装后打开论文的 arXiv 摘要页，而不是只打开 PDF 页，点击浏览器工具栏里的 Zotero 图标。保存后在 Zotero 中检查标题、作者、年份、arXiv 编号和 PDF 是否正确。

当前论文的摘要页是：

`https://arxiv.org/abs/2507.21407`

## 四、把当前论文加入 Zotero

推荐使用浏览器 Connector：

1. 打开上面的 arXiv 摘要页。
2. 点击 Zotero Connector。
3. 选择保存到 **My Library** 或新建的 collection，例如 `Graph-Augmented LLM Agents`。
4. 回到 Zotero，确认论文条目已经出现。
5. 如果 PDF 没有自动附加，把工作区里的 PDF 拖到该论文条目上，或使用条目的附件菜单选择 **Attach File…**。

也可以不用 Connector：

1. 在 Zotero 工具栏点击魔术棒 **Add Item by Identifier**。
2. 输入 `arXiv:2507.21407`。
3. Zotero 创建条目后，再把 `read` 文件夹里的 PDF 附加进去。

建议不要只把 PDF 当成一个没有作者、标题和年份的独立文件保存；先建立正确的父条目，再把 PDF 作为附件。

## 五、在 Zotero 中阅读和批注

1. 双击论文附件，在 Zotero PDF 阅读器中打开。
2. 高亮重要内容时，同时写一句批注，说明“这段内容为什么重要”。
3. 批注尽量保留页码。
4. 可以简单使用颜色：
   - 黄色：方法、定义、核心结论
   - 蓝色：实验、数据、证据
   - 红色：疑问、局限、可能的反例
   - 绿色：对自己项目有用的想法

批注的作用是帮助你回到原文；最终的论文理解应当写进 Obsidian 的论文笔记中。

## 六、在 Obsidian 中建立论文笔记

1. 打开：`Note\论文阅读笔记模板.md`。
2. 复制一份，改名为：

   `2507.21407 Graph-Augmented Large Language Model Agents.md`

3. 填写文件顶部的基本信息：标题、作者、年份、citekey、PDF 链接和 Zotero 链接。
4. 按模板完成这些部分：
   - 阅读目的
   - 一句话总结
   - 研究问题与背景
   - 核心贡献
   - 方法 / 系统框架
   - 实验与主要结果
   - 优点、局限与批评
   - 对当前研究的启发
   - 下一步行动

不要为了“填满模板”而写没有意义的内容。快速初读时只完成一句话总结、核心贡献、主要结果和局限即可。

## 七、把 Zotero 批注导入 Obsidian

1. 在 Obsidian 中打开刚创建的论文笔记。
2. 按 `Ctrl+P` 打开命令面板。
3. 搜索 `Zotero Integration`。
4. 第一次使用可以选择 **Insert notes into current document** 或相近的“导入当前文档”命令。
5. 在条目选择器中选择当前论文。
6. 选择要导入的 PDF annotations。
7. 将导入内容放到笔记底部的证据、页码或批注区域。
8. 回到正文，用自己的话完成总结、方法理解和研究启发。

如果要自动生成新笔记，可以在 Zotero Integration 的设置中配置 output path 和模板；第一次不建议先做复杂自动化，先把“导入批注到当前文档”跑通。

## 八、第一次完整实操

用当前这篇论文完成下面这次测试：

1. 在 Zotero 中安装并确认 Better BibTeX。
2. 用 Connector 或 arXiv 编号把论文加入 Zotero。
3. 把 `read` 中的 PDF 附加到 Zotero 条目。
4. 在 PDF 中做两处高亮，并各写一句批注。
5. 在 Obsidian 中打开 `C:\ZC\论文\Agent` 这个 vault。
6. 启用 Zotero Integration。
7. 复制论文阅读模板，创建当前论文笔记。
8. 用 Zotero Integration 把两处批注导入当前笔记。
9. 手动写出：
   - 这篇论文要解决什么问题；
   - 它的方法由哪几个部分组成；
   - 实验是否支持作者的结论；
   - 它对当前研究有什么用。
10. 在 `status` 中把 `unread` 改为 `read`，并填写 `read-date`。

以后每篇论文都重复这条路径：

**浏览器发现 → Zotero 保存条目和 PDF → Zotero 阅读批注 → Obsidian 整理总结 → 写下研究启发和下一步行动。**

## 九、遇到问题时先检查

- Zotero Integration 无法读取条目：确认 Zotero 正在运行，并确认 Better BibTeX 已启用。
- 找不到 PDF 批注：确认批注是在 Zotero PDF 阅读器中产生的，并尝试先保存或关闭 PDF 再导入。
- 导入没有格式：先使用插件自带的导入方式，不要立即修改模板。
- 生成引用失败：在 Zotero 中确认已有可用的 Quick Copy citation style。
- Obsidian 没有显示插件：确认打开的是 `C:\ZC\论文\Agent`，并重启 Obsidian。

