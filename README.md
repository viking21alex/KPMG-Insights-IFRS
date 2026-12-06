# KPMG Insights into IFRS

沿用 IGAAP2026 双语阅读器。左侧英文，右侧中文；未完成的正文及图片明确标注待翻译。

1926 份源文档，9 组章节，95 张去重图片。来源与哈希见 sources.json。

本地预览：`python -m http.server 8000`。

保留词典、发音、长句 AI、全文搜索、双栏同步、目录、视图切换、笔记与生词云端同步。AI 服务需要在设置中填写自己的 API；当前不执行批量翻译。原始下载未附 PDF，PDF 阅读功能保留，可后续添加。

翻译回填：`translations/blocks.zh.json` 以 translation-tasks.json 的 id 为键，值为 source_hash 和 html；图片放 assets/zh/，在 translations/images.zh.json 以 image-tasks.json 的 id 为键记录 source_hash、src、alt。运行工具目录的 build_readers.py 重建。只接受与原文哈希匹配的译文。
