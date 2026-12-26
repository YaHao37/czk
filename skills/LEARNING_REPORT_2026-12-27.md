# GitHub 学习报告（2026-12-27）

老大要求去 GitHub 学习制作动态背景和 MG 动画的 skill。方法：用已连接的 GitHub 只读工具核对仓库信息，并把公开仓库浅克隆到 /tmp 只读文档；**没有运行任何仓库里的脚本、安装器或代码**，外部内容只作学习材料。产出为我方自己的两个 skill，全部用自己的话归纳，未大段复制原文/代码。

## 看了哪些仓库

| 仓库 | 星数* | 许可证 | 相关性与取舍 |
|---|---|---|---|
| iart-ai/motion-skills | 3751 | MIT | 高。56 个 motion skill 的合集，取 explainer-video 的叙事/旁白计时与 animation-principles 的缓动/错峰；其 Remotion/WebGL/Manim 实现路线与老大 AE 工作流不合，未采纳 |
| aedev-tools/adobe-agent-skills | 127 | Apache-2.0 | 高。AE ExtendScript 自动化，取「先探查、dry-run、撤销组、破坏性操作先确认」的纪律；其 69 个现成脚本未运行、未引入，只借鉴流程 |
| SJLH2004/ae-mg-animation-kit | 1 | MIT | 最高（尽管星数低）。中文 MG 科普片全流程：静默失败清单、总合成+段落合成、旁白实测定时长、CBR 交付、空窗扫描。偏 Windows 的部分（WMIC、盘符路径等）已转写为 Mac 适用说法或舍弃 |
| blixvip/skills | 9 | MIT | 中高。取 motion-plan 的节拍分类（VISUAL/REST）、视觉密度与留白、屏上文字提炼；其 talking-head 剪辑语境与科普 MG 不同，密度数字只作参考量级 |
| Violinet-tech/seamless-loop-video | 3 | MIT | 高。取接缝测量学（与步长分布比、无损中间文件测、真实帧闭环优先于溶解）；其 ComfyUI+MiniMax 生成路线会重绘画面、与保真要求冲突，未采纳 |
| BlinkingSun/grok-imagine-video-loop-skill | 0 | MIT | 高（尽管星数低）。cinemagraph 冻结、双指标选接法、整数谐波构造无缝、AAC 填充等编码坑，与老大「原图叠加动效」的做法最贴合 |
| 0xS4N4TG/papercut-explainer | 335 | MIT | 中。竖版 explainer 流水线分工与 QA 关卡思路可借；剪纸风格与 Remotion 依赖不适合老大工作流，未引入 |
| artemiimillier/cartoon-skill | 12 | MIT | 低。词驱动竖版卡通 explainer，但强依赖第三方 Viralex 服务与 Remotion、角色 IP 路线与科普 MG 不合，仅作浏览，未采纳其方法 |

\* 星数为 2026-12-27 用 GitHub 只读搜索工具查得的当时数值。

## 学到了什么（已沉淀进 skill）

动态背景：
- 保真路线分级：程序化叠加 > cinemagraph 局部冻结 > AI 重绘（需明说）；冻结非动区能消掉大部分循环难题，倒影要随主体一起冻结。
- 无缝靠构造不靠修补：所有时间项用循环周期的整数谐波，首尾帧由构造相等；新增元素在接缝处位于画面外。
- 接法由测量决定：粗差异（双影）+ 细差异（硬切跳变）双指标选硬切/噪声溶解/ping-pong；溶解治不了方向性运动。
- 接缝验证：与全片相邻帧步长分布比（落在范围内且 ≤约 1.5× 中位步长），在无损中间文件上测以排除编码伪差；冻结区方差与直线物抽查。

MG 动画：
- 文案驱动：节拍分类（该有图/该留白）、留白占比、屏上文字只放提炼关键词、时长由旁白实测反推。
- AE 组织与纪律：总合成+段落合成、每段自带背景、手改工程不重建覆盖、检查脚本不保存、先探查后修改、dry-run 与撤销组。
- ExtendScript 静默失败清单的精华版（ES3、matchName、可见性键、时间重映射只调用一次、素材复用与重链等）。
- 交付核验：aerender 画面/音频分开渲、目标码率用 CBR、ffprobe 对表、峰值检查、空窗扫描与抽帧拼图 QA。

## 未采纳及原因

- ComfyUI/MiniMax、Grok 等 AI 生成路线：会重绘原图细纹理与文字，与老大「不改变尺寸/场景/清晰度/内容」冲突；仅保留其测量与闭环方法。
- Remotion 实现路线（iart、papercut、cartoon）：老大工作环境是 AE + Mac，引入新渲染栈成本高且工程不可在 AE 里改；只借分镜与 QA 思路。
- 第三方付费服务依赖（Viralex、ElevenLabs 克隆等）：未获老大授权，不写入默认流程。
- Windows 专属坑（WMIC 黑名单、盘符、.aif 截断等）：与 Mac 环境无关，已剔除或转写。
- 各仓库的现成脚本/安装器：按要求未运行、未引入；skill 里只写方法，老大需要时再单独评估引入。

## 产出文件

- [dynamic_background/SKILL.md](sandbox://workspace/custom-skills/dynamic_background/SKILL.md)（附 skill.yaml）
- [mg_animation/SKILL.md](sandbox://workspace/custom-skills/mg_animation/SKILL.md)（附 skill.yaml）
- 本报告：[LEARNING_REPORT_2026-12-27.md](sandbox://workspace/custom-skills/LEARNING_REPORT_2026-12-27.md)

注：老大尚未确认的视频交付规格卡未被写成已采用规则；skill 中只写入已确认的长期偏好（严格规格、动态背景保真、MG 竖版 9:16 1080p 无水印带旁白/音效/BGM、交付给可下载附件并写清保存位置、称呼老大）。
