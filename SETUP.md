# FogPurification 主页维护

- [主页内容](https://github.com/ljj13/me#readme)由 main 分支 README.md 提供。此仓库名为 me，GitHub 账号页与本仓库各自独立。
- [Pages 入口](https://ljj13.github.io/me/)使用 gh-pages 分支根目录的 index.html，暂时跳转至上述 README。保留同目录历史 SVG。更新 README 时无需重建跳转页。
- output 分支由 snake.yml 更新，仅用于深浅两种贡献蛇图片。不要将它设为 Pages 发布源。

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
