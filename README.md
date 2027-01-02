<p align="center"><img src="./assets/icon.png" width="104" alt="学习计时图标"></p>
<h1 align="center">学习计时 · StudyRounds</h1>
<p align="center">每轮学了多久，中间休息了多久，今天一共学了多久。</p>
<p align="center"><strong><a href="https://github.com/2587222854-source/StudyRounds/raw/refs/heads/main/downloads/StudyRounds-1.0.8-macOS-Universal.zip">下载最新版 v1.0.8（ZIP · 869 KB）</a></strong>　·　<a href="https://2587222854-source.github.io/StudyRounds/">打开介绍页，观看 33 秒演示</a>　·　<a href="./downloads/SHA256SUMS.txt">核对 SHA-256</a>　·　<a href="#versions">全部版本</a></p>

最新版支持 **Apple 芯片和 Intel Mac，需 macOS 14 或更高版本**。此版本尚未使用 Apple Developer ID 签名，也未经过 Apple 公证，macOS 可能阻止打开。

![两轮学习示例，第一轮计入 30 分钟，休息 8 分钟，第二轮计入 45 分钟](./assets/preview.png)

<a id="versions"></a>
## 全部版本

| Mac 版 | 主要更新 | 安装包 |
| --- | --- | ---: |
| **v1.0.8** | **最新** · 跨过零点且间隔超过 4 小时才换天，窗口显示版本号 | [下载 ZIP · 869 KB](https://github.com/2587222854-source/StudyRounds/raw/refs/heads/main/downloads/StudyRounds-1.0.8-macOS-Universal.zip) |
| **v1.0.7** | 将「今天」和日期选择放进「历史记录」 | [下载 ZIP · 712 KB](https://github.com/2587222854-source/StudyRounds/raw/refs/heads/main/downloads/StudyRounds-1.0.7-macOS-arm64.zip) |
| **v1.0.6** | 支持暂停今日学习，暂停或结束时忽略最后一段休息 | [下载 ZIP · 699 KB](https://github.com/2587222854-source/StudyRounds/raw/refs/heads/main/downloads/StudyRounds-1.0.6-macOS-arm64.zip) |
| **v1.0.5** | 手动记录可以展开或收起 | [下载 ZIP · 675 KB](https://github.com/2587222854-source/StudyRounds/raw/refs/heads/main/downloads/StudyRounds-1.0.5-macOS-arm64.zip) |
| **v1.0.4** | 新增「结束今日学习」和每日总结 | [下载 ZIP · 656 KB](https://github.com/2587222854-source/StudyRounds/raw/refs/heads/main/downloads/StudyRounds-1.0.4-macOS-arm64.zip) |
| **v1.0.3** | 自动记录两轮学习之间的休息 | [下载 ZIP · 593 KB](https://github.com/2587222854-source/StudyRounds/raw/refs/heads/main/downloads/StudyRounds-1.0.3-macOS-arm64.zip) |
| **v1.0.2** | 开始学习后自动最小化，后台继续计时 | [下载 ZIP · 565 KB](https://github.com/2587222854-source/StudyRounds/raw/refs/heads/main/downloads/StudyRounds-1.0.2-macOS-arm64.zip) |
| **v1.0.1** | 新增走神扣时，每次少算 5 分钟 | [下载 ZIP · 560 KB](https://github.com/2587222854-source/StudyRounds/raw/refs/heads/main/downloads/StudyRounds-1.0.1-macOS-arm64.zip) |
| **v1.0.0** | 首版，支持学习计时、手动补记和导出记录 | [下载 ZIP · 403 KB](https://github.com/2587222854-source/StudyRounds/raw/refs/heads/main/downloads/StudyRounds-1.0.0-macOS-arm64.zip) |

v1.0.8 起支持 Apple 芯片与 Intel Mac，之前的版本仅支持 Apple 芯片。均需 macOS 14 或更高版本。各版本共用本机记录，旧版可能无法保留新版新增的数据。降级前请先退出应用，备份「资源库」内的 Application Support/StudyRoundsLocal 文件夹。

## 坐了 88 分钟，实际学了多久？

| 时间 | 做了什么 | 计入学习 |
| --- | --- | ---: |
| 09:00–09:35 | 学习 35 分钟，点过一次「走神 −5 分钟」 | 30 分钟 |
| 09:35–09:43 | 两轮之间休息 8 分钟 | 0 分钟 |
| 09:43–10:28 | 第二轮学习 | 45 分钟 |
| **合计** | **休息 8 分钟，走神扣除 5 分钟** | **1 小时 15 分钟** |

## 用法

1. 点「开始学习」，窗口自动最小化，计时在后台继续。
2. 走神了就点「走神 −5 分钟」。每点一次，结算时少算 5 分钟，起止时间保持不变。点错了可以撤销。
3. 点「结束本轮」开始休息。下一轮开始后，这段间隔才计入休息。暂停或结束今天的学习时，正在计时的休息整段不计。
4. 点「结束今日学习」查看总结。用「历史记录」按日期回看，也可以导出 CSV。忘记计时可在「手动记录」里直接输入 930 和 1045 补记。

## 熬夜学习怎么算？

跨过零点，且新一轮开始时距上一轮结束超过 4 小时，才会换到新的学习日。正好 4 小时仍算前一天。正在计时的一轮不会被拆分，导出时可同时查看学习日期和实际日期。

## 安装和数据

下载并解压 ZIP，将「学习计时」拖入「应用程序」。应用无需注册，记录保存在这台 Mac 的当前用户目录，换电脑前请先备份。页面截图和视频均使用示例数据。
