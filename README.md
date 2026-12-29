<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/lizy0627/lizy0627/main/assets/studio.svg#still">
  <img src="./assets/studio.svg" alt="你好，我是 lizy0627。欢迎来到小白熊的代码工坊！">
</picture>

我用 **C++ 和 Qt** 写桌面应用，也用 **Python** 和 **TypeScript** 做开发工具。

### <img src="./assets/git.svg" width="26" alt="" align="absmiddle"> [Git 教学模拟器](https://github.com/lizy0627/GitTeachingSimulator) · 画出分支

在模拟仓库里用 `git add` 暂存文件，看看哪些改动进了暂存区。再合并分支，看提交图上的两条线在哪里交汇。

### <img src="./assets/forge.svg" width="26" alt="" align="absmiddle"> [ForgePilot](https://github.com/lizy0627/ForgePilot) · AI 写，你审

你先看计划，点头后 AI 才在独立的 Git 工作树里改 C++ 代码、跑测试。看过差异，再决定是否采纳。

### <img src="./assets/shelf.svg" width="26" alt="" align="absmiddle"> 还有四个小抽屉

[C++ 服务器](https://github.com/lizy0627/cpp-webserver)&ensp;[Qt 影音](https://github.com/lizy0627/QtMediaPlayer)&ensp;[AgentOS](https://github.com/lizy0627/Agent_Project)&ensp;[2048](https://github.com/lizy0627/Game2048)

<details>
<summary><img src="./assets/bear.svg" width="24" alt="" align="absmiddle"> <b>彩蛋 · 小白熊丢了一个分号</b></summary>

小白熊本地编译通过了，队友拉下最新提交却发现少了一个 `;`。看看它的操作，分号去哪儿了？

```sh
git add bear.cpp
# 想起漏了一个分号，打开编辑器补上，保存
git commit -m "这次肯定行"
git push
```

<details>
<summary><b>揭晓答案</b></summary>

**分号还在小白熊的工作区。** `git add` 暂存的是当时的文件内容，之后补的分号没进这次提交。

再执行一次 `git add bear.cpp`，用 `git diff --cached` 确认分号在里面，然后提交并推送修复。

[看看小白熊编译失败时的表情 →](https://github.com/lizy0627/Agent_Project/blob/main/codex_bear_asset_pack/states/07_build_failed.png)

</details>
</details>
