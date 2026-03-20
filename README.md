# PaperTrans (PDF AI Translator)

> 论文翻译工具 — 让学生读懂每一篇论文

## 简介

PaperTrans 是一款 AI 驱动的 PDF 论文翻译工具，提供**三种翻译风格**，帮助学生和研究人员更好地理解英文学术论文。

### 核心价值

同一篇论文，三种翻译风格：

| 风格 | 特点 | 适用场景 |
|------|------|----------|
| **学术版** | 严谨翻译，术语保留原文+括号注释 | 论文精读、引用参考 |
| **通俗版** | 降低门槛，用类比解释概念 | 快速理解、入门学习 |
| **学习版** | 翻译+笔记，高亮重点+术语卡片 | 学习笔记、知识积累 |

### 差异化

- 🎯 **多风格翻译** — 市场上独一无二
- 📚 **学术专注** — 翻译质量 > 通用翻译
- 🎓 **学生友好** — 面向学生，非商务用户

---

## 功能特点

### P0 — 核心功能

- [x] PDF 文件上传（≤ 20MB）
- [ ] 文本提取（保留段落结构）
- [ ] 分段翻译（GPT-4 API）
- [ ] 风格选择（学术/通俗/学习）
- [ ] 双语对照显示
- [ ] 结果导出（PDF/Word/Markdown）

### P1 — 体验优化

- [ ] 术语高亮
- [ ] 翻译进度显示
- [ ] 历史记录
- [ ] 响应式设计

---

## 技术架构

### 前端

```
Next.js 14 (App Router)
├── app/
│   ├── page.tsx          # 首页
│   ├── translate/        # 翻译页
│   └── result/           # 结果页
├── components/
│   ├── Upload.tsx        # 上传组件
│   ├── StyleSelect.tsx   # 风格选择
│   ├── DualView.tsx      # 双语对照
│   └── Export.tsx        # 导出组件
└── lib/
    ├── api.ts            # API 调用
    └── pdf.ts            # PDF 处理
```

### 后端

```
FastAPI (Python)
├── api/
│   ├── upload.py         # 文件上传
│   ├── translate.py      # 翻译核心
│   └── export.py         # 导出功能
├── core/
│   ├── pdf_parser.py     # PDF 解析
│   ├── translator.py     # 翻译引擎
│   └── style_prompts.py  # 风格 Prompt
└── main.py               # 入口
```

### 技术栈

- **前端**: Next.js 14, React, TypeScript, Tailwind CSS, PDF.js
- **后端**: FastAPI, Python 3.11+
- **AI**: OpenAI GPT-4 API
- **存储**: OSS（文件存储）
- **部署**: TBD

---

## 快速开始

### 前置要求

- Node.js 18+
- Python 3.11+
- OpenAI API Key

### 安装

```bash
# 克隆仓库
git clone https://github.com/yide-ai/pdf-ai-translator.git
cd pdf-ai-translator

# 前端安装
cd frontend
npm install

# 后端安装
cd ../backend
pip install -r requirements.txt
```

### 配置

```bash
# 后端环境变量
cp backend/.env.example backend/.env
# 编辑 .env 填入 OPENAI_API_KEY
```

### 运行

```bash
# 启动后端
cd backend
uvicorn main:app --reload

# 启动前端（另一个终端）
cd frontend
npm run dev
```

访问 http://localhost:3000

---

## API 概览

| 端点 | 方法 | 描述 |
|------|------|------|
| `/api/upload` | POST | 上传 PDF 文件 |
| `/api/translate` | POST | 开始翻译 |
| `/api/translate/{id}/progress` | WS | 翻译进度 |
| `/api/result/{id}` | GET | 获取翻译结果 |
| `/api/export/{id}` | GET | 导出翻译结果 |

详细 API 文档请参考 [API.md](./docs/API.md)

---

## 开发计划

### Week 1：基础架构
- [ ] 项目初始化（前后端）
- [ ] 部署基础环境
- [ ] PDF 上传与存储
- [ ] 基础 UI 框架

### Week 2：核心功能
- [ ] PDF 文本提取
- [ ] 翻译 API 集成
- [ ] 学术版翻译实现
- [ ] 双语对照显示

### Week 3：体验优化
- [ ] 通俗版 + 学习版风格
- [ ] 进度显示
- [ ] 术语高亮
- [ ] 导出功能

### Week 4：上线准备
- [ ] 错误处理与边界情况
- [ ] 性能优化
- [ ] SEO 基础配置
- [ ] 部署上线

---

## 贡献

欢迎贡献！请查看 [CONTRIBUTING.md](./CONTRIBUTING.md)

---

## 许可证

MIT License

---

## 联系方式

- GitHub Issues: https://github.com/yide-ai/pdf-ai-translator/issues

---

*让每一篇论文都触手可及 📚*