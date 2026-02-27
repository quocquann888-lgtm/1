# 抖音视频采集与自动生成工具

一个自动化的抖音视频采集、筛选、下载和仿生成系统。

## 功能特性

- 🔍 **智能搜索采集**：通过关键词自动搜索和采集抖音热门视频
- 📊 **灵活筛选**：按点赞数、评论数、播放量等维度筛选高质量视频
- ⬇️ **批量下载**：自动下载符合条件的视频到本地
- 🎬 **自动生成**：基于热门视频特征自动生成类似风格的新视频
- ⚙️ **配置管理**：YAML配置文件支持自定义参数

## 项目结构

```
douyin_videoer/
├── README.md                  # 项目说明文档
├── requirements.txt           # Python依赖库
├── config.yaml               # 配置文件模板
├── main.py                   # 主程序入口
├── src/
│   ├── __init__.py
│   ├── fetcher/              # 抓取模块
│   │   ├── __init__.py
│   │   ├── search.py         # 搜索采集逻辑
│   │   └── downloader.py     # 视频下载逻辑
│   ├── filter/               # 筛选模块
│   │   ├── __init__.py
│   │   └── analyzer.py       # 数据分析筛选
│   └── generator/            # 生成模块
│       ├── __init__.py
│       ├── video_maker.py    # 视频合成与生成
│       └── utils.py          # 工具函数
├── data/
│   ├── raw_videos/           # 原始下载视频存储
│   ├── generated_videos/     # 自动生成视频存储
│   └── video_info.json       # 视频元信息数据库
└── logs/                     # 日志文件
```

## 快速开始

### 环境要求
- Python 3.8+
- ffmpeg
- 其他见 requirements.txt

### 安装

```bash
# 克隆仓库
git clone https://github.com/quocquann888-lgtm/1.git
cd 1

# 安装依赖
pip install -r requirements.txt

# 下载ffmpeg（Windows）
choco install ffmpeg
# 或 macOS
brew install ffmpeg
# 或 Linux
sudo apt-get install ffmpeg
```

### 配置

编辑 `config.yaml` 设置您的搜索关键词、筛选条件等：

```yaml
search:
  keywords:
    - "美食"
    - "搞笑"
  max_results: 50

filter:
  min_likes: 1000
  min_comments: 100
  max_download_count: 10

generator:
  enabled: true
  output_quality: 720p
```

### 运行

```bash
# 执行完整流程：搜索 -> 下载 -> 生成
python main.py

# 仅搜索采集
python main.py --search-only

# 仅下载
python main.py --download-only

# 仅生成
python main.py --generate-only
```

## 开发路线图

- [ ] Phase 1: 搜索采集与筛选下载功能
- [ ] Phase 2: 视频分析与自动生成基础版本
- [ ] Phase 3: AI增强（AI配音、自动字幕、内容识别）
- [ ] Phase 4: Web UI & API 接口
- [ ] Phase 5: 云部署与定时任务

## 注意事项

⚠️ **重要提示**：
- 本项目仅供学习与技术研究使用
- 请遵守抖音平台的使用条款与反爬虫政策
- 下载的内容仅供个人学习，不作商业用途
- 生成的视频需要确保不侵犯原作者著作权

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request！