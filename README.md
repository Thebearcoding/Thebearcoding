<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/flight-night.svg">
  <img width="100%" src="./assets/flight-day.svg" alt="熊昕然 Xinran Xiong · 蓝熊飞越北京，列车从桥上驶过">
</picture>

<div align="center">

<a href="https://athebear.com/homepage/"><img src="./assets/typing.svg" width="640" alt="Reading agent harnesses line by line. Running them for real. Contributing to open source." /></a>

<a href="https://athebear.com/homepage/">个人主页</a>　·　<a href="https://athebear.com/notes/">研究笔记</a>　·　<a href="https://athebear.com/teaching/">互动课程</a>　·　<a href="https://github.com/search?q=author%3AThebearcoding+is%3Apr+is%3Apublic&amp;type=pullrequests">我的 PR</a>

<a href="https://athebear.com"><img src="https://img.shields.io/badge/Blog-athebear.com-2A8BD8?style=flat-square" alt="Blog" /></a>&emsp;<a href="https://athebear.com/notes/lcc-s01-agent-loop/"><img src="https://img.shields.io/badge/Harness_%E7%B2%BE%E8%AF%BB-17_%E7%AF%87-136CB3?style=flat-square" alt="Harness 精读 17 篇" /></a>&emsp;<img src="https://komarev.com/ghpvc/?username=Thebearcoding&label=Views&color=2A8BD8&style=flat-square" alt="访问量" />

</div>

<img align="right" width="76" src="./assets/bear.png" alt="athebear" />

嗨，我是 **熊昕然（Xinran Xiong）**，也叫 **athebear**，在北京航空航天大学读书，平时喜欢摄影。

我研究多模态推理，最近和 [wu-jintao](https://github.com/wu-jintao) 一起在昇腾 A3 上优化 [MiniMax-H3 的 4K 图像生成](https://github.com/wu-jintao/MiniMax-H3-Ascend-Optimization)。我把排队的提示词[合成一批送进编码器](https://github.com/vllm-project/vllm-omni/pull/12456)，编码 5 条提示词的时间从 **413 毫秒降到了 125 毫秒**。

<table>
<tr>
<td width="50%" valign="top">
<a href="https://wu-jintao.github.io/MiniMax-H3-Ascend-Optimization/zh/"><img src="./assets/minimax.svg" width="100%" alt="MiniMax-H3 昇腾 4K 图像对比，扫描线掠过日落山湖"></a>
<p><strong><a href="https://github.com/wu-jintao/MiniMax-H3-Ascend-Optimization">MiniMax-H3 · 昇腾 4K 生图</a></strong></p>
<p>我把昇腾 A3 的 4K 实际出图做成交互对比页，可以拖动分隔线查看局部细节，再核对对应的推理改动。</p>
<p><a href="https://wu-jintao.github.io/MiniMax-H3-Ascend-Optimization/zh/">查看 4K 对比</a> · <a href="https://github.com/wu-jintao/MiniMax-H3-Ascend-Optimization/pull/1">已合并 PR</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Thebearcoding/amc-evidence-memory"><img src="./assets/evidence.svg" width="100%" alt="EvidenceWeave 图文记忆，蓝熊在雨夜检索图片和笔记"></a>
<p><strong><a href="https://github.com/Thebearcoding/amc-evidence-memory">EvidenceWeave Memory</a></strong></p>
<p>给智能体做的图文记忆服务。在 CPU 上检索对话和图片，返回原文与原图，方便核对回答的依据。</p>
<p><a href="https://github.com/Thebearcoding/amc-evidence-memory#method">检索方法</a> · <a href="https://github.com/Thebearcoding/amc-evidence-memory#install-and-configure">本地运行</a></p>
</td>
</tr>
</table>

### 🤝 开源贡献

<img src="./assets/pr-accelerator.svg" width="21" height="21" align="absmiddle" alt=""> &nbsp; **[vLLM-Omni](https://github.com/vllm-project/vllm-omni)** &nbsp; ★ 8.4k &nbsp; · &nbsp; 已提交 [#12454](https://github.com/vllm-project/vllm-omni/pull/12454) [#12455](https://github.com/vllm-project/vllm-omni/pull/12455) [#12456](https://github.com/vllm-project/vllm-omni/pull/12456)<br>
为昇腾跨芯片权重预取、扩散输出的共享内存传输和批量文本预编码分别提交了优化方案。

<img src="./assets/pr-stream.svg" width="21" height="21" align="absmiddle" alt=""> &nbsp; **[Tencent / WeKnora](https://github.com/Tencent/WeKnora)** &nbsp; ★ 39.7k &nbsp; · &nbsp; 已合并 [#4956](https://github.com/Tencent/WeKnora/pull/4956)<br>
修复流式客户端漏读默认 SSE 事件的问题。即使服务端省略事件名，正文和错误提示也能送达。

<img src="./assets/pr-search.svg" width="21" height="21" align="absmiddle" alt=""> &nbsp; **[FlashRAG](https://github.com/RUC-NLPIR/FlashRAG)** &nbsp; ★ 3.6k &nbsp; · &nbsp; 已合并 [#257](https://github.com/RUC-NLPIR/FlashRAG/pull/257)<br>
把空检索的精度记为零，让整批评测继续运行，并为这类边界情况补了四项回归测试。

<img src="./assets/pr-terminal.svg" width="21" height="21" align="absmiddle" alt=""> &nbsp; **[BaoCode](https://github.com/baocode-dev/baocode)** &nbsp; ★ 1.1k &nbsp; · &nbsp; 已合并 [#437](https://github.com/baocode-dev/baocode/pull/437)<br>
在 Claude Code 启动时点击「立即发送」，客户端会记住这次操作，等进程就绪后发出消息。

<img src="./assets/pr-editor.svg" width="21" height="21" align="absmiddle" alt=""> &nbsp; **[openfilm](https://github.com/openfilm/openfilm)** &nbsp; ★ 10.9k &nbsp; · &nbsp; 已合并 [#27](https://github.com/openfilm/openfilm/pull/27) [#28](https://github.com/openfilm/openfilm/pull/28) [#29](https://github.com/openfilm/openfilm/pull/29)<br>
给视频智能体的编辑器修正配音时长，避免同名素材互相覆盖，并支持离线保存链接目录。

<sub>★ 为上游仓库在 2026 年 12 月 19 日的 Star 数。</sub>

### 🛠️ 传一张 4K 图要多久？

一张 4096 × 4096 的 8 位 RGB 图像占 48 MiB。原来，生成进程每传一张图都要申请和释放共享内存。我在 [vLLM-Omni #12455](https://github.com/vllm-project/vllm-omni/pull/12455) 里让它循环复用一组缓冲区。在 ARM64 Linux 单机测试中，每帧的进程间往返耗时从 **36.42 毫秒降到了 2.88 毫秒**。

### 🔬 读 Agent Harness

<a href="https://athebear.com/notes/agent-eng-roadmap/"><img src="./assets/hero.svg" alt="Athebear 的 Agent 终端动画" width="100%" /></a>

我把 [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) 的 17 课逐一跑了一遍。读代码时觉得理所当然的事，换成真实请求有时就变了。

- [上下文压缩](https://athebear.com/notes/lcc-s08-context-compact/)把旧结果换成文件路径后，模型又把代码读了好几遍。24 次请求累计发出了近 90 万个字符。
- [后台任务](https://athebear.com/notes/lcc-s11-background-tasks/)早已跑完，模型却要等我再说一句话才能看到结果。
- [多智能体协作](https://athebear.com/notes/lcc-s13-agent-teams/)里，Lead 说要用 worktree，实际却没创建。
- [工作流](https://athebear.com/notes/lcc-s16-workflow-runtime/)的三个审查步骤各报了一遍同一个问题，到最后汇总时模型才发现重复。

[从第一课开始读](https://athebear.com/notes/lcc-s01-agent-loop/) · [MiniMind-V 视觉语言模型互动课](https://athebear.com/minimind-v-course/course/) · [课程源码](https://github.com/Thebearcoding/minimind-v-course)

<sub>17 篇笔记的原文转载自 shareAI-lab/learn-claude-code，导读、运行记录与参考答案由 Claude Code 撰写。MiniMind-V 课程由 Claude 生成。</sub>

### 📃 最近的笔记

<!-- BLOG-POST-LIST:START -->
- [learn-claude-code s17：Goal Loop，没达标就别停](https://athebear.com/notes/lcc-s17-goal-loop/)
- [learn-claude-code s16：Workflow Runtime，把固定流程写成能续跑的脚本](https://athebear.com/notes/lcc-s16-workflow-runtime/)
- [learn-claude-code s15：Integrated Harness，十几种机制挂在同一个循环上](https://athebear.com/notes/lcc-s15-integrated-harness/)
- [learn-claude-code s14：MCP Tools，工具不再写死在代码里](https://athebear.com/notes/lcc-s14-mcp-plugin/)
- [learn-claude-code s13：Agent Teams，一个 Lead 带几个常驻队友](https://athebear.com/notes/lcc-s13-agent-teams/)
<!-- BLOG-POST-LIST:END -->

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/github-snake.svg" />
  <img alt="贪吃蛇吃掉贡献图的动画" src="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/github-snake.svg" />
</picture>

</div>

<div align="center">

### 🧰 日常

<img src="https://skillicons.dev/icons?i=python,ts,go,flutter" alt="Python, TypeScript, Go, Flutter/Dart" />

开发时用 Claude Code、Codex、Cursor。

<div>&nbsp;</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/contrib-3d-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/contrib-3d-light.svg" />
  <img alt="3D 贡献图" src="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/contrib-3d-light.svg" />
</picture>

<table>
  <tr>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/stats-dark.svg" />
        <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/stats-light.svg" />
        <img alt="GitHub 活动统计" src="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/stats-light.svg" />
      </picture>
    </td>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/languages-dark.svg" />
        <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/languages-light.svg" />
        <img alt="公开仓库的语言分布" src="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/languages-light.svg" />
      </picture>
    </td>
  </tr>
</table>

</div>

<details>
<summary>🛩️ 彩蛋 · 蓝熊的夜航</summary>

三颗星星，一趟飞行。看看蓝熊能不能把它们全带回来。

<img src="./assets/star-flight.svg" width="100%" alt="蓝熊驾驶小飞船，沿着星球上空的航线接住三颗星。">

</details>
