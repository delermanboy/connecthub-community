[![ConnectHub · 发布动态 · 点赞与评论 · 社区界面原型](showcase/cover.jpg)](https://delermanboy.github.io/connecthub-community/)

# ConnectHub

一个可交互的社区前端原型，展示从浏览动态到参与讨论的过程。

**[↗ 在线体验](https://delermanboy.github.io/connecthub-community/)**　 ·　 [界面预览](#界面预览)　 ·　 [本地运行](#本地运行)

## 一次完整的界面体验

1. 从首页进入动态流，浏览帖子和侧栏话题。
2. 用快速发布框写一条短动态，观察列表变化。
3. 给帖子点赞或添加评论，查看互动状态。

这是前端原型，适合体验页面交互。请勿在演示中填写私人信息。

## 界面预览

| 动态与话题 | 社区首页 |
| :---: | :---: |
| [![动态与话题](showcase/detail.jpg)](showcase/detail.jpg) | [![社区首页](showcase/home.jpg)](showcase/home.jpg) |

## 本地运行

在仓库根目录启动一个静态文件服务器。

~~~sh
python -m http.server 8000
~~~

打开 [本地页面](http://localhost:8000/index.html)。入口文件为 [`index.html`](index.html)。

线上演示使用 [main 分支](https://github.com/delermanboy/connecthub-community/tree/main)。默认分支保留原始版本。
