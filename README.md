# Feature Design Skill

`feature-design` 把产品需求、实际内容和参考资料变成设计稿。可以用它给已有产品加功能，也可以为新项目建立自己的视觉方向。

## 设计稿示例

两组界面由可编辑的 HTML/CSS 设计稿渲染。下载仓库或安装包后，打开 `examples/index.html` 可查看源稿、试点预约和跳转原文，再自行改版。 [设计稿源文件](examples/)

### 沿用现有产品设计

![录音详情和每日回顾共用字级、边距和原声组件的并排界面设计稿](feature-design/references/images/recording-recap.png)

### 同一内容，两种视觉方向

![同一场书店夜读活动的两套手机预约设计稿，左边是编辑推荐式，右边使用 TP‑7 的纸面纹理、等宽信息和右对齐的蓝色按钮](feature-design/references/images/bookshop-reservation.png)

<details>
<summary>书店封面素材</summary>

封面由内置 ImageGen 生成，用于两种风格的同一场活动。

```text
Generate a single landscape 3:2 editorial photograph for an original indie bookshop evening reading event UI. Early night, a small warmly lit reading table close-up, an open unprinted/illegible text book on tactile dark olive cloth, a closed dark indigo clothbound book next to it, translucent amber reading-lamp glow from left, soft tall-shape suggestions of a nocturnal city through the far background window, intimate and quietly cinematic. A few papers at edge, no faces and no people, no readable text, no logos or inscriptions, no watermarks, no collage, no device or UI. Art directed as a museum-quality warm editorial cover photo, high-level visible shapes, dark pine green / amber palette, real material grain and restrained composition. Image crop should still read in a horizontal 2:1 UI thumbnail; keep the book within the middle 60%.
```

</details>

## 1. 安装和调用

从 [Releases](https://github.com/ZhaoLegs/feature-design-skill/releases/latest) 下载 `feature-design-kit.zip`，或克隆本仓库。将整个 `feature-design` 文件夹复制到下列任一目录，保留 `SKILL.md` 及其配套文件。

| 使用范围 | 放置位置 |
| --- | --- |
| 自己的多个项目 | `~/.agents/skills/feature-design/` |
| 团队的一个项目 | 项目根目录下的 `.agents/skills/feature-design/` |

在 macOS 或 Linux 终端中，进入解压后的目录，执行以下命令即可添加到个人 Skill 目录。

```bash
mkdir -p "$HOME/.agents/skills"
cp -R ./feature-design "$HOME/.agents/skills/"
```

团队使用时，选择项目目录这一种放法，并将 `feature-design` 文件夹随项目交接。在对应项目打开 Codex，输入 `$feature-design` 调用。CLI 可以用 `/skills` 查看。如果安装后没出现在列表里，重启 Codex。 [Codex 官方安装与调用说明](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 2. 准备什么资料

起步给一段需求、一份能放进页面的真实内容，以及一组有说明的参考即可。有现成材料时，直接附上文件或链接。

| 资料 | 它帮 AI 做什么 | 推荐给法 |
| --- | --- | --- |
| 目标和场景 | 确定页面的主任务和信息优先级 | 说明给谁用、从哪里进入、进来最想完成哪件事。 |
| 项目代码、组件库或设计规范 | 找到真实的字号、组件、间距和交互状态 | 附最接近新功能的代码位置、Figma 组件或相关规范。 |
| 当前页面和以前的参考图 | 校准实际看到的构图、密度、字距和视觉节奏 | 给一张常用页面和一张与新功能最像的页面。不同风格的参考也可以分工，像「图 A 参考构图」「图 B 参考正文」。 |
| 以前的反馈 | 确定哪些规则沿用，哪些地方这次要调整 | 贴出几条已经定下的决定，例如「长文行距宽一点」「内容准备好才给入口」。 |
| 内容样本和目标交付 | 用真实长度和状态排版，决定需要做到哪一步 | 给典型文案或数据、一个边界样例、设备和交付形式。交互较复杂时加一段录屏。 |

**给现有产品加功能**时，代码或设计规范能让新稿用上已经做过验证的组件。截图能补充规则落到屏幕上是什么样。曾经的反馈能说明你为什么做了那个选择。三类材料越一致，首稿越容易贴近预期。

**从零做或想换风格**时，给目标用户、真实内容和一到两张有明确借鉴点的图。可以先用同一份内容试一张关键页的两个方向，再校准版式、视觉密度和主要操作。仅有文字想法时，也可以先产出一张带假设的方向稿。

## 3. 可直接复制的需求模板

```text
用 $feature-design 帮我设计【功能或页面】。

使用场景【谁在什么情况下打开页面】
主路径【从哪里进来 → 先看到什么 → 做什么 → 完成后去哪】
实际内容【贴一份文案、数据或照片，补一个长内容或空状态】
现有设计【首页、相近页面、组件库或代码位置，有就提供】
风格参考【图 A 想借鉴什么，图 B 想借鉴什么】
已经确定的规则【此前反馈或本次必须满足的要求】
目标尺寸【设备、屏幕尺寸或响应式要求】
交付形式【Figma 设计稿 / 可点原型 / 可运行页面】
本轮范围【先做哪张关键页，以及要放在一起对照的方案或版本】
```

已有资料可以先贴进去。遇到必须决定的入口、交付形式或品牌方向时，Skill 会根据具体阻塞提问。其余细节可以先用合理假设跑出一稿。

## 4. 走一遍看怎么用

例如要给一个新书店做活动预约页，可以这样发。

> 用 `$feature-design` 为北街书店做手机预约原型。读者点开活动链接，要尽快确认时间和座位。样例活动是「夜读《看不见的城市》」，周六 19:30，北街书店二楼，余 3 席。先用同一份数据对比两张关键页，一张用书店编辑推荐的构图，一张参考 TP‑7 详情页的纸面排版和任务编辑的蓝色保存按钮。选定后补满员和预约成功状态。

第一轮对比时，两张稿使用相同的文案、尺寸和状态。看读者能不能快速找到时间和余位，再看书店希望读者先认识活动还是先筛场次。第二轮把反馈写成可验证的动作。

> 保留编辑推荐的书封和标题，把余位提前到时间旁边。用一个占两行的活动名再跑一次，确认首屏仍能看到预约按钮。

上方的两组设计稿有对应的选材说明和检查方法。 [Skill 内的设计示例](feature-design/references/examples.md)

## 5. 交付前看这三处

1. **主路径**　用户第一眼能判断要做什么，点下去的结果和返回路径清楚。
2. **真实内容**　同一设备上核对长标题、空状态和关键文案。对照的是同一份数据和交互状态。
3. **风格与交付**　确认实际沿用的组件和可以调整的点。请 Codex 写清产物位置、预览方式、实际验证过的行为和仍待确认的假设。Figma 交付需要当前会话有相应文件访问或编辑权限。

## 开源许可

本仓库采用 [MIT 许可证](LICENSE)。
