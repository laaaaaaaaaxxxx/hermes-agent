## 自构建

oss:自构建
- What:
  - agent: 自维护 fork：[laaaaaaaaaxxxx/hermes-agent](https://github.com/laaaaaaaaaxxxx/hermes-agent)，本机克隆 `~/agentic/projects/hermes-agent`；上游：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)。
- 否定方案:
  - human: 向上游提 PR——「我其实不太建议 PR 的，因为 PR 的话，我们这个linear issue  没那么容易关」
- How:
  - agent: 换装 → 本机安装 `~/.hermes/hermes-agent` 的 `origin` 指本 fork、`upstream` 指官方，`hermes update` 从本 fork 的 `main` 快进；`ui-tui/src` 一变，下次启动 `hermes` 自己重编 TUI
  - agent: 跟上游 → 本克隆的 `main` 合进 `upstream/main` 后推送，再 `hermes update`；fork 带着自有提交时，`hermes update` 只提示、不替你同步上游
  - agent: 跑 ui-tui 测试 → `ui-tui/node_modules` 与 `ui-tui/packages/hermes-ink/node_modules` 软链到本机安装的同名目录，`@hermes/ink` 指向 `packages/hermes-ink/src/entry-exports.ts`（本克隆不构建它的 `dist`）
- must never:
  - agent: 用 rebase 跟上游——本机安装按 `pull --ff-only` 拉 fork，`main` 被改写就快进不了
  - agent: 在 `~/.hermes/hermes-agent` 里直接改代码——`hermes update` 会把它当本地改动 stash，补丁游离在 fork 之外
- status:
  - agent: 2026-12-14 fork 已建，`main` 落在上游 `af037b0` 上加本仓库补丁；本机安装改从 fork 更新

oss:分支
- What:
  - agent: `main` 是唯一的长期分支，承载全部自有补丁。
- Rules:
  - agent: 基线是上游 `af037b0e765c`（2026-12-10），即换装前本机在跑的版本

---

## 补丁

commit:回车等在途的粘贴落地后再提交
- title:
  - 🐛 fix(EPY-1243): 回车等在途的粘贴落地后再提交
- What:
  - agent: 括号粘贴还没落进输入框时到达的回车，连同它之后的按键一起排队，粘贴落地后按原顺序回放。
- Why:
  - agent: Warp 的输入框把粘贴和回车连着写进 PTY，两者落在同一次读入；粘贴经 Promise 落地、回车同步提交，发出的是粘贴前的草稿，粘贴随后被丢弃。
- How:
  - agent: 上游修掉同一问题 → 合上游时丢弃本条
- tests:
  - agent: `composerConcurrentAttach.test.tsx` 新增同一次读入的粘贴加回车，空草稿与带旧内容各一遍；改前提交 `['']`，改后提交 `['pasted']` 与 `['old pasted']`。
