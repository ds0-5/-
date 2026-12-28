# 百题斩

面向大学生的数据结构与算法 AI 刷题工具：碎片化刷题 + 遗忘曲线复习 + RAG 溯源讲解。

当前题库三门课共 482 题：数据结构与算法 116、离散数学 105、C++程序设计 261。题目来自 Resource Star 的绩点题库，用 scripts/import_jidian.py 导入；原 272 道数据结构旧题已替换。书架保持最初版竖版小书卡，点开弹出 460px 档案框（保存档案 / 生成万能方案 / 今日复习）；刷题页支持课程章节筛选、上一题/下一题、重点标记；统计页支持一刷/二刷/三刷进度、重点题、错题本和薄弱点。前端公共请求、转义、登录检查集中在 web/common.js（练习页与统计页使用）。

## 技术栈
FastAPI · SQLite · Chroma 向量库 · 本地 Ollama(qwen2.5:3b / bge-m3) · BM25 + RRF 混合检索

## 环境要求
- Python 3.10+
- 本地跑 Ollama，并拉取模型：qwen2.5:3b、bge-m3

## 上手步骤

1. 创建并激活虚拟环境

       python -m venv venv
       venv\Scripts\activate          # Windows
       source venv/bin/activate       # macOS / Linux

2. 安装依赖

       pip install -r requirements.txt

3. 准备配置文件

       copy .env.example .env         # Windows
       cp .env.example .env           # macOS / Linux

4. 拉取 Ollama 模型（需先装好 Ollama 并让它运行）

       ollama pull qwen2.5:3b
       ollama pull bge-m3

5. 重建向量索引（必做，向量库不进仓库）

       python build_index.py

6. 启动后端

       uvicorn app.main:app --reload

启动后浏览器打开 `web/` 下的页面（`practice.html` 等）。

## 跑测试

    pytest

注意：`test_rag_search` 需要本机 Ollama 正在运行。

## API 端点
- `/courses`、`/questions`、`/check`：以题代练
- `/review`、`/due`：复习与待复习
- `/learn/questions`：专项练习
- `/rag/search`、`/rag/explain`：RAG 搜题与讲解
- `/wrong`、`/stats/weakpoints`、`/stats/progress`、`/focus`：错题本、薄弱点、课程进度与重点题
- `/admin/*`：题目增删改
- `/profile`、`/recommend`：档案与推荐

## 换题库

    venv\Scripts\python.exe scripts\import_jidian.py [绩点index.html路径]
    venv\Scripts\python.exe build_index.py

第一条会清掉旧题、旧答题记录和旧复习排期，保留用户和档案；第二条重建向量索引。不传路径时默认读当前桌面的 Resource Star。

## 目录结构
- `app/api/routers/`：10 个接口模块
- `app/services/`：业务逻辑（quiz_service、rag_service）
- `app/config.py`：配置（所有可变配置走 `.env`）
- `web/`：前端页面（纯 HTML）+ `theme.css` + `auth.js` + `common.js`
- `scripts/import_jidian.py`：换题库导入脚本；`scripts/legacy/`：早期三份一次性导入脚本（旧题库用，已停用）
- `data/`：`yinku.db` 主库、`chroma_db/` 向量库（可用 `build_index.py` 重建）、`suanfa_考点卡片/` 老师笔记、`backups/` 换题库前备份、`questions.bak` 早期 98 题原始来源（保留）
- `docs/`：`项目现状-2026-12-22.md` 当前状态、`M3-复习算法设计.md`
- `交接文档/`：2026-11 的历史交接资料，路径与课程现状已过时，以本 README 和 docs/项目现状为准
- `eval/`：旧版检索用例与评测脚本（基于旧题库，待按新题库更新）
- `tests/`：接口基础测试
