# 百草学堂（Flask 版）

Web 综合实验（团队）的课程作业。上传一张中草药的照片，页面会给药材名和把握度，同时列出盛产地、性味归经、药效、用法用量这些资料。另外做了药材图鉴、识别闯关和数据统计三个页面。

想直接跑起来，去 Releases 下载 `baicao-xuetang_flask_v1.0.0.zip`（约 47MB，模型和图片都在里面），按包里的《组员使用说明.md》操作就行。

## 怎么运行

Windows 上最省事。先装 Python 3.10 以上，安装时记得勾选 Add python.exe to PATH，然后：

1. 解压压缩包
2. 双击 `1-首次安装.bat`，等它把依赖装完（PyTorch 有两百多 MB，大概 5 到 15 分钟）
3. 双击 `启动百草学堂.bat`，等十几秒，浏览器会自己打开 127.0.0.1:8020
4. 不用了双击 `停止百草学堂.bat`，把端口放掉

手动起也可以：

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

macOS 或 Linux 把激活那行换成 `source .venv/bin/activate`。

## 文件说明

- `app.py`：9 条路由，首页、图鉴、详情、识别、闯关、重置、统计和媒体
- `app_config.py`：端口、上传大小限制、路径和日志
- `db.py`：SQLite 两张表 recognize_log 和 quiz_log，第一次运行自动建
- `core/predictor.py`：推理部分，TTA、按中文名合并概率、置信度分级
- `ml_assets/`：模型权重、class_names.json、herb_knowledge.json、特征库缓存
- `templates/`、`static/`：8 个 Jinja2 模板和页面样式
- `media/`：167 张图鉴图、166 张闯关图

技术上是 Python 3.13 + Flask 3 + PyTorch（CPU）+ torchvision + Pillow + SQLite，模型用 ResNet18 做迁移学习，分 163 类，加了 10 视角 TTA。拿 167 张示例图试过，Top-1 98.8%，Top-3 99.4%。

## 团队成员

- yi-qianqiu：建仓库，维护代码和文档
- TO-ma228：小组成员
- wowlnx：小组成员

## 分工

三个人一起做的，大致这样分：

| 谁 | 做什么 |
| --- | --- |
| yi-qianqiu | 后端：9 条路由、识别模型接入和 TTA 推理、SQLite 两张表、打包和部署说明 |
| TO-ma228 | 前端：8 个页面模板和样式表、图鉴和识别结果页的排版、页面走查和截图 |
| wowlnx | 数据：156 味药材的字段整理（别名、性味、归经、盛产地、药效、用法用量）、图鉴图片的分类和替换 |

还剩下的小事，做完在 Issues 里回一句：

- TO-ma228：手机实拍 10 张常见药材试识别，把认错或者把握度低的记下来（Issue #1）
- wowlnx：抽查 20 味药的盛产地、药效、用法用量，有问题按格式列出来（Issue #2）

实验报告也是分开写的，各写自己那部分，最后一个人统稿。

## 几句说明

模型权重 43MB，超过 GitHub 网页端单文件 25MB 的限制，所以能直接跑的完整包放在 Releases，仓库里只留这份说明。

识别结果和药材资料是课程演示用的，不能当用药依据，真要用药还是听医生的。
