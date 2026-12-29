[![ConnectHub · 发布动态 · 点赞与评论 · 社区界面原型](showcase/cover.svg)](https://delermanboy.github.io/connecthub-community/)

# ConnectHub

一个可交互的社区前端原型，展示从浏览动态到参与讨论的过程。

**[↗ 在线体验](https://delermanboy.github.io/connecthub-community/)**　 ·　 [界面预览](#界面预览)　 ·　 [本地运行](#本地运行)

## 从这里开始

点「浏览动态」进入内容流，可以体验发布、点赞与评论。页面里的用户、动态和统计数字都是演示数据，项目未连接真实社区后台。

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
