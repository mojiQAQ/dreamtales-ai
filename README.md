<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# DreamTales AI - 儿童故事生成器

使用 Gemini AI 和 Veo 自动生成带有插图和视频的儿童故事。

## 本地运行

**前置要求：** Node.js 18+

1. 安装依赖：
   ```bash
   npm install
   ```

2. 配置环境变量：
   ```bash
   # 复制环境变量示例文件
   cp .env.example .env
   
   # 编辑 .env 文件，添加你的 Gemini API Key
   # 从这里获取: https://aistudio.google.com/apikey
   ```

3. 启动开发服务器：
   ```bash
   npm run dev
   ```

4. 打开浏览器访问 http://localhost:3000

## 部署到 Vercel

1. 推送代码到 GitHub 仓库

2. 在 Vercel 中导入项目

3. 配置环境变量：
   - 在 Vercel 项目设置中添加环境变量：
   - `GEMINI_API_KEY=your_actual_api_key`

4. 部署！

### 环境变量说明

- `GEMINI_API_KEY`：你的 Gemini API 密钥（必需）
  - 从 [Google AI Studio](https://aistudio.google.com/apikey) 获取

## 构建生产版本

```bash
npm run build
```

构建产物将生成在 `dist` 目录中。

## 预览生产构建

```bash
npm run preview
```

## 技术栈

- React 19
- TypeScript
- Vite
- Tailwind CSS
- Google Gemini API
- Google Veo (视频生成)
