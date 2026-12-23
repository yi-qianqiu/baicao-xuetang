# 百草学堂 · 中草药识别 Web 站（Flask 版）

课程作业「Web 综合实验（团队）」作品：上传一张中草药照片，返回**药材名、把握度、盛产地、性味归经、药效、用法用量与注意事项**，另配药材图鉴、识别闯关与数据统计三个页面。

> **只想直接跑起来？** 到 [Releases](../../releases) 下载 **百草学堂_Flask分享包.zip**（约 47MB，含模型与全部素材），解压后按包内《组员使用说明.md》三步启动即可。

## 功能

- **拍照识别**：ResNet18 迁移学习，163 类中草药；10 视角 TTA、纯分类概率排序，Top-1 98.8% / Top-3 99.4%（167 张示例图实测）
- **知识库**：156 味药材，字段含别名、分类、性味、归经、盛产地、药效、主治、用法用量、注意事项
- **药材图鉴**：按清热药、解表药等 18 个分类浏览，附详情页
- **识别闯关**：随机出图答题，答题记录入库
- **数据统计**：识别次数、较高可信占比、答题正确率（SQLite 持久化）

## 快速开始

```
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python app.py                  # 默认 http://127.0.0.1:8020/
```

Windows 下也可直接双击 `1-首次安装.bat` → `启动百草学堂.bat`（自动建环境、起服务、开浏览器）。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `app.py` | 9 条路由：首页 / 图鉴 / 详情 / 识别 / 闯关 / 重置 / 统计 / 媒体 |
| `app_config.py` | 端口、上传限制、路径与日志配置 |
| `db.py` | sqlite3 两张表：`recognize_log`、`quiz_log`，首次运行自动建表 |
| `core/predictor.py` | 推理：TTA、按中文名聚合、置信度分级、相似度提示 |
| `ml_assets/` | 模型权重、`class_names.json`、`herb_knowledge.json`、特征库缓存 |
| `templates/`、`static/` | 8 个 Jinja2 模板 + 墨绿宣纸风样式 |
| `media/` | 167 张图鉴图、166 张闯关图 |

## 团队成员

| GitHub 账号 | 角色 |
| --- | --- |
| yi-qianqiu | 项目创建者、仓库维护 |
| TO-ma228 | 小组成员 |
| wowlnx | 小组成员 |

## 技术栈

Python 3.13 · Flask 3 · PyTorch（CPU）/ torchvision · Pillow · SQLite · Jinja2

## 说明

- 模型权重 43MB，超过 GitHub 网页端单文件 25MB 上限，因此**完整可运行包放在 Releases**，仓库内只放项目说明文档。
- 识别结果与药材资料仅供学习与课程演示，**不构成用药建议**，临床用药请遵医嘱。
