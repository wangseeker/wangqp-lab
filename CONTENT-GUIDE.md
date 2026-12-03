# 网站内容更新指南

> 代谢与衰老实验室网站 · 非技术向操作手册
> 所有内容都是 Markdown 文本文件，用普通文本编辑器就能改。

---

## 一、准备工作

1. 用编辑器打开项目文件夹：`/Users/kevinwang/.reasonix/vault/WangQPLab_page`
   - 推荐安装 **VS Code**（免费，微软官网下载），或直接用 Mac 自带的「文本编辑」
   - 用「文本编辑」时注意：格式菜单 → 制作纯文本，避免保存成 .rtf
2. 本指南涉及的文件，都在项目根目录（或 `_members/`、`news/` 等子目录）

## 二、页面 ↔ 文件对照表

| 网站页面 | 编辑哪个文件 |
|---|---|
| 首页（简介、加入我们、研究方向卡片） | `index.md` |
| 研究方向 + 代表论文 | `research/index.md` |
| 团队成员页 | `team/index.md` |
| 成员个人页（每人一个） | `_members/` 文件夹里，如 `wang-qiaoping.md` |
| 最新动态 | `news/index.md` |
| 联系我们 | `contact/index.md` |
| 站点标题、副标题、邮箱 | `_config.yaml` |
| 图片（logo、成员照片等） | `images/` 文件夹 |
| 英文版页面 | `en/` 文件夹（结构同中文） |
| 英文版成员姓名/身份 | `_data/members_en.yaml` |

## 二·补充、英文版（/en/）怎么改

- 英文页都在 `en/` 文件夹，和中文页一一对应：`en/index.md`（首页）、`en/research/index.md`、`en/publications/index.md`、`en/team/index.md`、`en/news/index.md`、`en/contact/index.md`。
- 每个中英文页的 front matter 都有 `alt_url`，指向另一种语言的同一页；页面顶部的「EN / 中文」按钮就是靠它跳转。**新增或改名页面时，两边的 `alt_url` 要同步改。**
- 英文页 front matter 必须写 `lang: en`，否则会混进中文导航（中文页不用写 `lang`）。
- 团队页的英文姓名和身份在 `_data/members_en.yaml`；照片、角色（`role`）仍以 `_members/` 里的中文成员文件为准。
- 英文新闻页 `en/news/index.md` 只放英文标题，链接回中文原文；新增动态时中文、英文两边各加一条。
- 英文站名、简介在 `_config.yaml` 的 `title-en` / `subtitle-en` / `description-en`，改这里会同时更新所有英文页的顶部标题和浏览器标题。
- 王巧平老师的中文简历在 `_members/wang-qiaoping.md`，英文简历在 `en/team/wang-qiaoping/index.md`，两页通过 `alt_url` 互链；英文团队页的 PI 卡片会直接链到英文简历页。

## 三、常见操作（照抄改数字即可）

### 1. 新增一条最新动态

打开 `news/index.md`，**复制任意一行**，粘贴，改日期和标题、链接：

```markdown
- **2025/12/23** [Diabetologia | 中山大学王巧平团队破解糖尿病新机制！SEC16B基因被发现是调控血糖的关键"开关"](https://yxysz.sysu.edu.cn/wangqpgroup/zh-hans/article/65)
```

- `**2025/12/23**` = 日期（加粗显示）
- `[标题](链接)` = 方括号里是显示的标题，圆括号里是点击跳转的网址

### 2. 新增一名成员

1. 打开 `_members/` 文件夹，复制 `wang-xiaolong.md`，重命名为新成员名字（如 `zhang-san.md`）
2. 打开新文件，改成：

```markdown
---
name: 张三
image: images/photo.jpg
role: phd
affiliation: 中山大学药学院
---

2025 级博士研究生。研究方向为代谢与衰老。
```

3. `role` 可选值：`principal-investigator`（PI）、`postdoc`（博士后）、`phd`（博士）、`master`（硕士）
4. 有照片就把照片放进 `images/`，把 `image` 改成 `images/张三.jpg`

### 3. 修改研究方向或论文

打开 `research/index.md`：
- 研究方向正文：直接改对应小节文字
- 代表论文：复制一条论文的 `数字. 作者. 标题. *期刊* 年份. [链接](doi链接)`，改内容

### 4. 修改联系方式

打开 `contact/index.md` 和 `_config.yaml`（`links.email` 那行），改地址和邮箱。

### 5. 替换 logo 或图片

- logo：把新图命名为 `logo.png`，覆盖 `images/logo.png`（建议透明背景、宽度 ≥ 400px）
- 成员照片：放 `images/`，改成员文件里的 `image` 字段

## 四、改完如何查看效果

在项目文件夹打开终端，运行：

```bash
./preview.sh
```

浏览器自动打开预览页。改完内容后**重新运行** `./preview.sh` 即可看到最新效果（它会自动重新构建）。

## 五、如何发布到线上（Gitee）

改完并确认效果后，终端执行：

```bash
bundle exec jekyll build      # 重新生成网站文件
git add -A
git commit -m "更新内容：这里写你改了什么"
git push origin master        # 推送到 Gitee
```

如果使用 Gitee Pages 的自动部署，推送后稍等 1-2 分钟，线上自动更新。

---

## 小贴士

- **不确定改对没有**：先复制原文件备份（如 `index.md.bak`），改坏了就删掉改坏的文件、把备份改回原名
- **格式错误**：Markdown 用 `#` 标题、`-` 列表、`**加粗**`、`[文字](链接)`，照现有文件的样子改即可
- **问 AI**：把要改的内容告诉 AI（比如"把邮箱改成 xxx"），让 AI 直接帮你改，改完跑 `./preview.sh` 确认

---

## 六、官网（dpcms）与本仓库的双站同步

官方站点与自建站是**同一批内容的两处发布**，改动必须两站同时落地。

### 站点信息

| 项目 | 值 |
|---|---|
| 后台入口 | https://dpcms.sysu.edu.cn/wangqp-prod/zh-hans/user/login |
| 平台 | 戴文站群 2.0（Drupal 10），CAS/NetID 登录 |
| 前台 | https://dpcms.sysu.edu.cn/wangqp-prod/zh-hans |
| 同站别名 | https://yxysz.sysu.edu.cn/wangqpgroup/zh-hans （同一实例） |

### 内容对照

| 官网 | 本仓库 |
|---|---|
| 新闻 node--article（alias `/article/NN`） | `_posts/YYYY-MM-DD-article-NN.md` |
| 成果页 node--page（alias `/scientific achievements`） | `publications/index.md` |
| 团队页 node--page（alias `/team`） | `team/index.md` + `_members/` |
| 研究方向页 | `research/index.md`、`research/*` |

### 同步流程

1. 先改仓库（仓库是内容真源），本地 `bundle exec jekyll build` 确认能构建
2. 在官网后台做同内容发布
3. 官网文章发布后，`_posts` 的 `source` 字段指向官网 `article/NN`
4. 同步更新 `index.md` 与 `news/index.md` 的「最新动态」列表
5. commit → push（`main` 分支自动构建并部署到 GitHub Pages）

### 已踩过的坑（2026-12 记录）

- **JSON:API 只读**：`PATCH /jsonapi/node/...` 返回 405「only read operations」，无法用 API 写入，只能走后台表单
- **新建文章必须勾选 promote + sticky**：不勾则不进「最新动态」列表（表单里是 checkbox，不勾就不提交）
- **新闻归类**：`category[]` = 115（最新动态）、`department[]` = 114（Latest News）
- **成果页条目样式**：`<li>` + 作者（通讯作者 `<u><strong>` 加粗下划线）+ 标题 `#3498db` + 期刊 `#d35400` + 卷期页 DOI
- **正文格式**：页面用 `full_html`，新闻用 `basic_html`
- 登录页样式有个迁移残留 bug：资源路径拼成 `/wangqp-prod/wangqp-prod/...`，只影响一个 CSS，不影响使用
