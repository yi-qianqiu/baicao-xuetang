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

剩下的小事分一下，做完在 Issues 里回一句就行：

- TO-ma228：用手机实拍 10 张常见药材（金银花、菊花、枸杞、陈皮这类都行），在识别页跑一遍，把认错或者把握度低于 70% 的记下来，附上原图和识别结果。
- wowlnx：抽查知识库里 20 味药的盛产地、药效、用法用量，看有没有空着或者明显不对的，按「药材名 + 哪一项有问题」的格式列出来。
- 两人都方便的话，再各写两句使用感受（哪里顺手、哪里别扭），后面改页面用得上。

## 几句说明

模型权重 43MB，超过 GitHub 网页端单文件 25MB 的限制，所以能直接跑的完整包放在 Releases，仓库里只留这份说明。

识别结果和药材资料是课程演示用的，不能当用药依据，真要用药还是听医生的。
