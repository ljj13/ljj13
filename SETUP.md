# FogPurification 主页维护

- [GitHub 个人主页](https://github.com/ljj13)展示公开同名仓库 ljj13/ljj13 默认分支根目录的 README.md。保持文件非空。
- gh-pages 分支仅保留前往个人资料页的快捷入口和历史 SVG。主页展示不依赖 Pages。
- output 分支由 snake.yml 更新，仅用于深浅两种贡献蛇图片。不要将它设为 Pages 发布源。

## 主页布局

技术栈保留一排图标，徽章只补充平台和自动化信息。概览并排展示统计和语言。活动区默认展示近 31 天趋势和贡献蛇，连续贡献、UTC 提交时段和 3D 年历共用一个折叠区。Metrics 和奖杯图作为备用资源，不在主页重复展示。检查图片时也检查 SVG 内部是否含有 Unexpected error 等错误文字。

## 维护与检查

在 Actions 里手动运行需要更新的任务，或等待每日调度。保留各工作流声明的写入权限，使用内置 GITHUB_TOKEN。

| 工作流文件 | 产物 |
| --- | --- |
| profile-stats.yml | profile-assets 下的 github-stats.svg 和 top-languages.svg |
| profile-summary-cards.yml | profile-summary-card-output 下的统计卡，主页引用 transparent |
| profile-activity.yml | profile-assets/activity-graph.svg |
| profile-trophy.yml | profile-assets/trophy.svg |
| metrics.yml | profile-assets/metrics.svg |
| profile-3d.yml | profile-3d-contrib 下的 3D 日历 |
| snake.yml | output 根目录的两张 github-contribution-grid-snake 图片 |

运行 `python -m unittest discover -s profile-tools` 检查本地生成脚本。手动检查 README 的浅色和深色显示、项目链接、头像、打字动画、技术徽章、访问计数与连续贡献卡。外部服务故障时保留文字和导航。

更改发布入口后，检查 Pages 部署记录和实际落点。若需撤销入口调整，仅回退 gh-pages 上对应提交，保留 output。
