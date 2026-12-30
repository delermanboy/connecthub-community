<a href="https://delermanboy.github.io/connecthub-community/"><img width="100%" src="reel/cover.jpg" alt="ConnectHub"></a>

<p align="center"><a href="https://delermanboy.github.io/connecthub-community/"><img width="32.8%" src="reel/open.svg" alt="前往社区"></a><a href="https://delermanboy.github.io/connecthub-community/reel/#demo"><img width="32.8%" src="reel/play.svg" alt="动态回应"></a><a href="https://delermanboy.github.io/delermanboy/watch/connecthub-community/"><img width="32.8%" src="reel/watch.svg" alt="短片 00:13"></a></p>

一个可交互的社区前端原型，展示从浏览动态到参与讨论的过程。

## 把心情贴在动态上

试着给一条动态加个回应，或者写一句自己的话。 [打开交互演示 ↗](https://delermanboy.github.io/connecthub-community/reel/#demo)

<a href="https://delermanboy.github.io/connecthub-community/reel/#demo"><img width="100%" src="reel/interaction.gif" alt="把心情贴在动态上"></a>

<sub>本地互动示例，不会向外发送内容。</sub>

## 一条动态的诞生

从动态流发布一条短消息，看看它如何出现在列表里。所有操作都在本地完成。 [观看 13 秒实录 ↗](https://delermanboy.github.io/connecthub-community/reel/#film)

<a href="https://delermanboy.github.io/connecthub-community/reel/#film"><img width="100%" src="reel/live.gif" alt="进入社区动态 · 在发布框写下想法 · 把新动态加入本地列表"></a>

## 一次完整的界面体验

1. 从首页进入动态流，浏览帖子和侧栏话题。
2. 用快速发布框写一条短动态，观察列表变化。
3. 给帖子点赞或添加评论，查看互动状态。

这是前端原型，适合体验页面交互。请勿在演示中填写私人信息。

<details>
<summary>展开原始界面截图</summary>

| 动态与话题 | 社区首页 |
| :---: | :---: |
| [![动态与话题](showcase/detail.jpg)](showcase/detail.jpg) | [![社区首页](showcase/home.jpg)](showcase/home.jpg) |

</details>

## 本地运行

在仓库根目录启动一个静态文件服务器。

~~~sh
python -m http.server 8000
~~~

打开 [本地页面](http://localhost:8000/index.html)。入口文件为 [`index.html`](index.html)。

线上演示使用 [main 分支](https://github.com/delermanboy/connecthub-community/tree/main)。默认分支保留原始版本。

---

<sub>[作品放映室](https://delermanboy.github.io/delermanboy/)　 /　 [全部 14 部短片](https://delermanboy.github.io/delermanboy/#works)　 ·　 接着看　[生信实验室 ↗](https://delermanboy.github.io/delermanboy/watch/bioinfo-learning-site/)</sub>
