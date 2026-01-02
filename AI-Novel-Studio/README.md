/AI-Novel-Studio
│
├── .github/workflows/       # 自动化流水线（未来接入 API 自动运行）
│
├── 01_Raw_Data/             # 【Manus 责任区】
│   ├── novel_list.csv       # 爬取到的二线热门清单
│   └── book_samples/        # 存放抓取到的原著 TXT 片段（按书名建文件夹）
│
├── 02_Deconstruction/       # 【NotebookLM 责任区】
│   ├── story_patterns.md    # 提取出的叙事模板（套路库）
│   └── characters_dna.json  # 结构化的人物特质库
│
├── 03_Blueprint/            # 【Claude 3.5 核心大脑区】
│   ├── world_setting.md     # 最终合成的世界观、力量体系
│   ├── character_profiles.md# 合成后的主角/配角设定
│   └── story_outline.md     # 1-50章的详细融合细纲
│
├── 04_Production/           # 【豆包/Coze 执笔区】
│   ├── draft/               # 存放 AI 产出的初稿（每章一个 .md）
│   └── edited/              # 存放你人工润色后的终稿
│
├── 05_Prompts/              # 【资产库】
│   ├── extraction_prompts/  # 专门用于提取基因的指令集
│   └── writing_style/       # 专门用于文笔迁移的指令集
│
└── README.md                # 项目总控、当前进度、以及各个 AI 的协作协议