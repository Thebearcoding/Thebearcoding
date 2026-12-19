<img align="right" src="./assets/bear.png" width="82" alt="athebear" />

# 熊昕然 · Xinran Xiong

我是 **athebear**，在北京航空航天大学读书。我研究多模态模型，也在从零写一个 Coding Agent，最近在做工具调用、上下文管理和会话恢复。平时喜欢摄影。

[个人主页](https://athebear.com/homepage/)　·　[研究笔记](https://athebear.com/notes/)　·　[互动课程](https://athebear.com/teaching/)　·　[博客](https://athebear.com/)

## 开源贡献

| 上游仓库 | 我的改动 | Pull request |
| --- | --- | --- |
| **[WeKnora](https://github.com/Tencent/WeKnora)**<br><sub>Tencent · ★ 39.7k</sub> | 修复客户端漏掉默认 SSE 消息和错误提示的问题 | 已合并 [#4956](https://github.com/Tencent/WeKnora/pull/4956) |
| **[openfilm](https://github.com/openfilm/openfilm)**<br><sub>openfilm · ★ 10.9k</sub> | 修正 WAV 配音时长，解决同名素材覆盖和链接目录离线后丢失素材的问题 | 已合并 [#27](https://github.com/openfilm/openfilm/pull/27) [#28](https://github.com/openfilm/openfilm/pull/28) [#29](https://github.com/openfilm/openfilm/pull/29) |
| **[vllm-omni](https://github.com/vllm-project/vllm-omni)**<br><sub>vllm-project · ★ 8.4k</sub> | 优化昇腾跨芯片权重预取、扩散模型输出传输和批量文本预编码 | 待合并 [#12454](https://github.com/vllm-project/vllm-omni/pull/12454) [#12455](https://github.com/vllm-project/vllm-omni/pull/12455) [#12456](https://github.com/vllm-project/vllm-omni/pull/12456) |
| **[FlashRAG](https://github.com/RUC-NLPIR/FlashRAG)**<br><sub>RUC-NLPIR · ★ 3.6k</sub> | 空检索按零分处理，避免评测中断，补充 4 项回归测试 | 已合并 [#257](https://github.com/RUC-NLPIR/FlashRAG/pull/257) |
| **[a7c2-tools](https://github.com/QAQLeonard/a7c2-tools)**<br><sub>QAQLeonard · ★ 1.5k</sub> | 相机校准文件内容变化后，离线转换工具不再复用旧缓存 | 已合并 [#35](https://github.com/QAQLeonard/a7c2-tools/pull/35) |
| **[baocode](https://github.com/baocode-dev/baocode)**<br><sub>baocode-dev · ★ 1.1k</sub> | 修复 Claude Code 启动期间点击「立即发送」无效的问题 | 已合并 [#437](https://github.com/baocode-dev/baocode/pull/437) |

<sub>★ 为上游仓库的 Star 数，统计于 2026 年 12 月 19 日。</sub>

另有 [MiniMax-H3 昇腾 4K 效果对比页](https://github.com/wu-jintao/MiniMax-H3-Ascend-Optimization/pull/1) 和 [karaoke 分页缓存修复](https://github.com/Trinkle23897/karaoke/pull/2)。[查看全部公开 PR](https://github.com/search?q=author%3AThebearcoding+is%3Apr+is%3Apublic&type=pullrequests)

## 项目与课程

- **[EvidenceWeave Memory](https://github.com/Thebearcoding/amc-evidence-memory)** 在 CPU 上检索图文记忆，返回原始证据，方便核对答案的依据。
- **[MiniMind-V](https://github.com/Thebearcoding/minimind-v-course)** 用 12 节互动课拆解一个 65M 参数的视觉语言模型，从图像编码讲到训练和推理。[在线学习](https://athebear.com/minimind-v-course/course/)
- **[工业缺陷检测](https://github.com/Thebearcoding/defect-detection-course)** 13 节课，30 多个交互演示。可以手动滑动卷积核，也可以试试 PatchCore 如何给异常打分。[在线学习](https://athebear.com/defect-detection-course/)

## 读 Agent Harness

[为什么压缩上下文后，24 次请求还是发出了近 90 万个字符？](https://athebear.com/notes/lcc-s08-context-compact/) 实验里，旧的工具结果被换成文件路径，模型又把相同的代码读了好几遍。

[从第一篇开始读](https://athebear.com/notes/lcc-s01-agent-loop/) · [后台任务什么时候才会被看见？](https://athebear.com/notes/lcc-s11-background-tasks/)

<sub>这 17 篇笔记转载自 <a href="https://github.com/shareAI-lab/learn-claude-code">shareAI-lab/learn-claude-code</a>，导读、运行记录与参考答案由 Claude Code 撰写。两套互动课程由 Claude 生成。</sub>

<details>
<summary>最近的笔记</summary>

<!-- BLOG-POST-LIST:START -->
- [learn-claude-code s17：Goal Loop，没达标就别停](https://athebear.com/notes/lcc-s17-goal-loop/)
- [learn-claude-code s16：Workflow Runtime，把固定流程写成能续跑的脚本](https://athebear.com/notes/lcc-s16-workflow-runtime/)
- [learn-claude-code s15：Integrated Harness，十几种机制挂在同一个循环上](https://athebear.com/notes/lcc-s15-integrated-harness/)
- [learn-claude-code s14：MCP Tools，工具不再写死在代码里](https://athebear.com/notes/lcc-s14-mcp-plugin/)
- [learn-claude-code s13：Agent Teams，一个 Lead 带几个常驻队友](https://athebear.com/notes/lcc-s13-agent-teams/)
<!-- BLOG-POST-LIST:END -->

</details>

<details>
<summary>GitHub 活动与统计</summary>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/github-snake.svg" />
  <img alt="贪吃蛇吃掉贡献图的动画" src="https://raw.githubusercontent.com/Thebearcoding/Thebearcoding/output/github-snake.svg" />
</picture>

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
</details>
