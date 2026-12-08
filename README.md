# csbook-support

《计算机科学全书》（Bits to Qubits）iPhone / iPad / Mac App 的支持页、隐私政策和使用条款，纯静态 HTML（无脚本、无统计、不引用外部资源），由 GitHub Pages 发布在 https://teancum.me/csbook-support/ 。

App Store Connect / TestFlight 里的「技术支持网址」填 `https://teancum.me/csbook-support/`，「隐私政策网址」填 `https://teancum.me/csbook-support/privacy.html`。

| 文件 | 内容 |
| --- | --- |
| `index.html` | 支持页：App 简介、常见问题、联系方式 |
| `privacy.html` | 隐私政策 |
| `terms.html` | 使用条款 |
| `icon.png` | App 图标，512 px（页面头图和 favicon） |
| `apple-touch-icon.png` | App 图标，180 px |

三个页面各自带一份相同的样式（颜色取自 App 的 `App/Core/Design/Theme.swift`），改样式时三处一起改。图标改版后直接替换两个 PNG，文件名和尺寸不变。

页面里的菜单名、按钮名和数字（187 章、8 卷、195 个实验、434 条术语）都对着 App 写的。App 改了数据的存法（`App/Core/Stores/UserStore.swift`）、开始联网或同步、改了联系邮箱、菜单或按钮的名字时，三个页面要和 App 一起更新（隐私政策同时改生效日期）。
