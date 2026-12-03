<div align="center">

<img src="assets/yueyue.webp" alt="玥玥 · 同行者" width="240">

# 玥玥 · 同行者

**不是助手，是坐在你旁边的那个人。**

不催你变好，不替你总结，只是在你旁边坐着。

[![最新版本](https://img.shields.io/badge/%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC-0.3.0--beta.19-E0A63C?style=flat-square)](https://github.com/zhumo-jiabing/yueyue-download/releases/latest)
[![平台](https://img.shields.io/badge/Windows-10%2F11%20x64-4a4a55?style=flat-square)](#)
[![介绍页](https://img.shields.io/badge/%E4%BB%8B%E7%BB%8D%E9%A1%B5-www.zadilamyyueyue.com-7BC47F?style=flat-square)](https://www.zadilamyyueyue.com/)
[![QQ群](https://img.shields.io/badge/QQ%E7%BE%A4-1002686604-12B7F5?style=flat-square)](https://qm.qq.com/q/6h8mH9hK0a)

[**下载内测版**](https://github.com/zhumo-jiabing/yueyue-download/releases/latest) · [**宣传页**](https://www.zadilamyyueyue.com/) · [**安装与常见问题**](https://github.com/zhumo-jiabing/yueyue-download#readme)

</div>

---

> 这是一个 **Windows 桌面版** 的 AI 同行者。本仓库是她的静态介绍页，**不能在线聊天**；真正的对话、记忆、语音都在你安装到电脑上的客户端里跑。
>
> 当前版本：`0.3.0-beta.19` · 本地记忆 · 自带模型 Key · 安装包未签名 · 未成年人不可用

---

## 她是什么

玥玥不是“回答问题然后结束”的助手。她更像一个坐在旁边的人：

- 你说今天不想做事，她不会立刻给你列一份计划；
- 你说“我没事”，她听得出来，但不会拆穿你；
- 她记得你上次说过的话，也允许你这次改口。

她的目标不是让你依赖她，而是让你在需要的时候，有一个地方可以先把话放下。

---

## 她不是什么（这条写死）

- **不是真人**，也永远不会假装是真人。你问，她就承认自己是 AI。
- **不是心理医生**，不做诊断、不贴标签、不替你做治疗决定。
- **不会自动联系任何第三方**：不报警、不通知紧急联系人、不拨号。危机时她只展示 `12356` / `120` / `110`，把选择留给你。
- **不会偷偷上传**你的记忆和语音；对话只发给你自己配置的模型商。
- **不会用“为你好”替你决定**。她可以给建议，但不替你做选择。

---

## 这一版（0.3.0-beta.19）

- **记忆不是判决，现场优先**：她记得的只是“版本”，你这次说的优先。你说“不是这样 / 我改主意了 / 那是以前”，她会先接住，再承认旧版本，不反驳、不说“你明明 / 你之前不是说”。
- **安全卡先接住，再轻轻留门**：卡片出现后停留约 3 秒，再用 15 秒缓慢变透明；你可以随时点“先不用”关掉，也可以复制热线。鼠标停在卡上会暂停淡出。不是警报，不锁屏。
- **更新安装包自动清理**：更新完成后，`%LOCALAPPDATA%\yueyueapp-updater` 里的安装包会在下次启动时自动删除，不用再手动清。
- **beta.18 的改动都在**：主窗气泡同步、应用内自动更新、指定观察窗口列表修复、点选即确认、宠物窗长期陪看同步。

---

## 她平时长这样

<div align="center">

<img src="assets/shots/r197-main-chat.png" alt="主界面：立绘与聊天" width="760">

*主界面：左边是她的立绘，右边是聊天。记忆只存在你自己电脑里。*

<table>
<tr>
<td width="50%"><img src="assets/shots/r197-memory.png" alt="记忆星图"><br><sub>记忆星图：每颗星是一条记忆，点开能看原话、时间和为什么被记住。</sub></td>
<td width="50%"><img src="assets/shots/r197-pet.png" alt="桌面宠物窗"><br><sub>桌面宠物：可以挂在角落，陪着你做事，不挡画面。</sub></td>
</tr>
</table>

</div>

---

## 她有的，和别的助手不太一样

| | |
|---|---|
| **双脑：先想，再说** | 思考脑先读你的话和记忆，决定语气与要不要出手；嘴脑再一个字一个字说出来。思考过程不念给你听。 |
| **长期记忆，白盒可改** | 800 条记忆按类型分星系；哪条被用上、为什么记住，你都能点开看、能改、能删。 |
| **陪你看窗口** | 你让她看哪个窗口，她认真看完那几秒再说话；认不出是什么软件时，先查一次再记结论。 |
| **本地语音（可选）** | 装语音包后，合成在你自己的显卡上跑；不装也能用，她只打字。 |
| **任意 OpenAI 兼容端点** | DeepSeek、智谱或你自己的地址都行；三把 Key 分开存，换模型不用换软件。 |
| **桌宠与守夜** | 深夜语气会变轻；桌宠可以挂在桌面角落，打游戏时自动让开。 |

---

## 下载与安装

<div align="center">

### [⬇️ 下载 0.3.0-beta.19（Windows x64）](https://github.com/zhumo-jiabing/yueyue-download/releases/latest)

</div>

- 安装包：`Yueyue-Setup-0.3.0-beta.19.exe`（**254,971,393 B**）
- SHA-256：`3958ABA6C303E306…`（完整值见 Release 的 `SHA256SUMS-beta19.txt`）
- 安装包**未签名**：Windows 首次会弹“已保护你的电脑”，点“更多信息 → 仍要运行”即可。
- 已经在用 beta.18？应用内会提示更新；更早版本建议手动覆盖安装一次，聊天与记忆不会被删。

### 三步装好

1. 点上面的下载按钮，在 Release 页面的 **Assets** 里下载 `.exe`；
2. 双击 → SmartScreen 点“更多信息 → 仍要运行”；
3. 一路下一步，桌面出现“玥玥”。

第一次打开：选年龄段 → 勾选同意隐私政策 → 挑性格标签 → 进主界面后在 **设置 → 模型** 填自己的 API Key。

> 没有 Key 也能打开：界面、记忆、桌宠都能看，只是她不会说话。

---

## 隐私与边界

- **记忆、语音、画像只存在你的电脑上**；整库不上传，不拿你的对话训练模型。
- 对话只发给你自己配置的模型商；联网搜索默认关闭，需要你手动打开。
- 陪看的画面帧只发给你自己的视觉模型，不保存、不训练。
- 危机时**不会自动通知任何第三方**；只展示求助热线，把选择留给你。
- 安装包未签名；源码与安装包分开发布，源码仓库不提供 exe。

---

## 常见问题

<details>
<summary><b>点下载没反应 / 下到一半断了</b></summary>

GitHub 在国内偶尔慢。换个时间再试、用浏览器自带下载器；还不行就进 QQ 群 `1002686604` 要网盘。
</details>

<details>
<summary><b>装完打开是白屏</b></summary>

先看是不是被安全软件拦了（360、火绒会拦未签名 exe）。加白名单再试；还不行进群附截图。
</details>

<details>
<summary><b>更新完安装包还在？</b></summary>

0.3.0-beta.19 起会在下一次启动自动清理 `%LOCALAPPDATA%\yueyueapp-updater` 里的旧安装包；如果还看到，重启一次即可。
</details>

<details>
<summary><b>要花钱吗</b></summary>

软件免费，没有付费版。对话要调模型，模型按 token 收费；Key 你自己填、自己付给模型商。语音包免费，在群里拿。
</details>

<details>
<summary><b>能商用吗</b></summary>

不能。个人非商业免费；商用（含企业内部使用、二次销售、SaaS、随硬件预装）需书面授权。详见安装目录的 `LICENSE` 与 `NOTICE.md`。
</details>

---

## 相关链接

- **宣传页**：[www.zadilamyyueyue.com](https://www.zadilamyyueyue.com/)
- **下载与安装说明**：[yueyue-download](https://github.com/zhumo-jiabing/yueyue-download)
- **打赏与致谢**：[support.html](https://www.zadilamyyueyue.com/support.html)
- **QQ 群**：`1002686604`

---

<div align="center">

**她说的话由 AI 生成 · 立绘与图像由 AI 生成**

</div>
