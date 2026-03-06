# Candidate Repository Audit

> 候选仓库审计记录，用于说明纳入或排除的依据。该文件仅保留仓库信息与筛选结论。

审计日期：`2026-03-06`

## 审计标准

- 创建时间 `>= 2025-09-06`
- 最近代码提交 `>= 2026-01-06`
- 默认质量门槛：
  - `Stars >= 100`
  - 非归档仓库
  - 非 fork
- 方向要求：
  - 与小说写作、短剧生产、漫剧制作、知识视频生成或创作者工具直接相关

## 状态说明

- `通过`：满足全部默认标准
- `观察`：方向相关，但时间、活跃度或质量信号不足
- `未找到`：原始名称或链接未找到可信对应仓库

## 审计结果

| 分类 | 候选名称 | 原始链接 | 匹配仓库 | 状态 | 审计结论 |
|---|---|---|---|---|---|
| 小说 | chinese-novelist-skill | https://github.com/xxx/chinese-novelist-skill | https://github.com/PenglongHuang/chinese-novelist-skill | 通过 | 创建时间新、最近仍有提交、社区活跃度达标 |
| 小说 | NovelCraft | https://github.com/NovelCraft-ai/NovelCraft | https://github.com/15673312611/AI_NovelCraft- | 观察 | 仅找到弱相关替代仓库，约 45⭐，质量信号不足 |
| 小说 | StoryWeaver | https://github.com/StoryWeaver-ai/StoryWeaver | https://github.com/linnyh/StoryWeaver | 观察 | 找到低活跃仓库，约 1⭐，工程信息不足 |
| 小说 | AI-Novel-Writer | https://github.com/ai-novel-writer/AI-Novel-Writer | https://github.com/1968320838/AI-Novel-Writer | 观察 | 相关性存在，但约 2⭐，缺少可验证能力 |
| 短剧 | Huobao-drama | https://github.com/huobao-drama/huobao-drama | https://github.com/chatfire-AI/huobao-drama | 通过 | 创建时间新、更新频繁、活跃度高 |
| 短剧 | DramaGen | https://github.com/DramaGen-ai/DramaGen | https://github.com/saint2706/dramaGenerator | 观察 | 匹配仓库较旧，创建与更新时间不满足默认时效 |
| 短剧 | ManhuaMaker | https://github.com/ManhuaMaker-ai/ManhuaMaker | https://github.com/minhdwien/Manhuamaker- | 观察 | 约 0⭐，描述与实现信息不足 |
| 短剧 | ShortDramaStudio | https://github.com/ShortDramaStudio/ShortDramaStudio | - | 未找到 | 未找到可信对应仓库 |
| 知识视频 | douyin-creator-toolkit | https://github.com/lid664951-crypto/douyin-creator-toolkit | https://github.com/lid664951-crypto/douyin-creator-toolkit | 通过 | 时间与基础质量门槛满足 |
| 知识视频 | HistoryVideoGen | https://github.com/HistoryVideoGen-ai/HistoryVideoGen | - | 未找到 | 未找到可信对应仓库 |
| 知识视频 | KnowledgeVideoMaker | https://github.com/KnowledgeVideoMaker-ai/KnowledgeVideoMaker | - | 未找到 | 未找到可信对应仓库 |
| 知识视频 | Open-Sora-Plus | https://github.com/Open-Sora-Plus/Open-Sora-Plus | - | 未找到 | 未找到可信对应仓库 |
| 小说 | NovelForge | https://github.com/NovelForge-ai/NovelForge | https://github.com/RhythmicWave/NovelForge | 观察 | 方向匹配且维护活跃，但创建时间早于默认半年窗口 |
| 小说 | StoryNexus | https://github.com/StoryNexus-ai/StoryNexus | https://github.com/StoryNexus/story-weaver | 观察 | 活跃度与质量信号偏弱 |
| 小说 | ChineseNovelAI | https://github.com/ChineseNovelAI/ChineseNovelAI | - | 未找到 | 未找到可信对应仓库 |
| 小说 | AI-Novel-Pro | https://github.com/AI-Novel-Pro/AI-Novel-Pro | https://github.com/wangxy0102-code/ai-novel-prototype | 观察 | 相关性有限，约 0⭐，质量信号不足 |
| 小说 | StoryCraft-LLM | https://github.com/StoryCraft-LLM/StoryCraft-LLM | - | 未找到 | 未找到可信对应仓库 |
| 短剧 | DramaNexus | https://github.com/DramaNexus-ai/DramaNexus | - | 未找到 | 未找到可信对应仓库 |
| 短剧 | ManhuaForge | https://github.com/ManhuaForge-ai/ManhuaForge | - | 未找到 | 未找到可信对应仓库 |
| 短剧 | ShortDramaGen | https://github.com/ShortDramaGen/ShortDramaGen | - | 未找到 | 未找到可信对应仓库 |
| 短剧 | MultiDrama | https://github.com/MultiDrama-ai/MultiDrama | - | 未找到 | 未找到可信对应仓库 |
| 短剧 | ComicStory | https://github.com/ComicStory-ai/ComicStory | https://github.com/Tsailgan/ComicStory | 观察 | 匹配仓库较旧，不满足默认时效 |
| 短剧 | DramaFlow | https://github.com/DramaFlow-ai/DramaFlow | https://github.com/dramaflow/web-research-by-gemini-in-chrome | 观察 | 名称接近，但方向不属于创作生产链路 |
| 知识视频 | KnowledgeForge | https://github.com/KnowledgeForge-ai/KnowledgeForge | https://github.com/benyichan/KnowledgeForge | 观察 | 偏知识方法论，不属于视频生成主链路 |
| 知识视频 | HistoryGen | https://github.com/HistoryGen-ai/HistoryGen | https://github.com/JuanCruzAbregu/HistoryGeneratorV2 | 观察 | 匹配仓库较旧，时效不满足 |
| 知识视频 | VideoKnowledge | https://github.com/VideoKnowledge-ai/VideoKnowledge | - | 未找到 | 未找到可信对应仓库 |
| 知识视频 | OpenVideoGen | https://github.com/OpenVideoGen-ai/OpenVideoGen | - | 未找到 | 未找到可信对应仓库 |
| 知识视频 | StoryVideo | https://github.com/StoryVideo-ai/StoryVideo | - | 未找到 | 未找到可信对应仓库 |
| 知识视频 | AI-Video-Pro | https://github.com/AI-Video-Pro/AI-Video-Pro | https://github.com/geekjourneyx/awesome-ai-video-prompts | 观察 | 匹配对象是资源清单，不是同名工具仓库 |
| 配套 | AnimateDiff-Plus | https://github.com/AnimateDiff-Plus/AnimateDiff-Plus | - | 未找到 | 未找到可信对应仓库 |
| 配套 | VideoAccelerator | https://github.com/VideoAccelerator-ai/VideoAccelerator | - | 未找到 | 未找到可信对应仓库 |
| 配套 | AI-Voice-Pro | https://github.com/AI-Voice-Pro/AI-Voice-Pro | https://github.com/sparobanks/Complete-AI-Voice-Projects | 观察 | 非同名仓库，且活跃度较弱 |
| 配套 | ComfyUI-Video | https://github.com/ComfyUI-Video/ComfyUI-Video | https://github.com/nomadoor/ComfyUI-Video-Stabilizer | 观察 | 匹配对象为插件子项目，且更新时间超出窗口 |

## 备注

- 部分候选名称更接近概念性命名，而不是已落地且可验证的开源仓库名。
- 若后续作为扩展清单纳入，可单独增加 `Emerging` 或 `Watchlist` 分类，避免与主清单混排。
