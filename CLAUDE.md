# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 常用指令

- **安装依赖**: `npm install`
- **启动开发服务器**: `npm run dev` (nodemon 自动重启，默认 http://localhost:3000)
- **启动生产服务器**: `npm start`
- **执行所有测试**: `npm test` (使用 Node.js 内建测试执行器 `node --test`)
- **执行单一测试文件**: `node --test test/server-utils.test.js`
- **Puppeteer 冒烟测试**: `node test-fingerprint.js` (需先启动开发服务器)

## 项目架构

使用 FingerprintJS V4 进行浏览器指纹采集的测试网站，结合多层次指纹技术和智能相似度比对。

### 文件结构

- **`server.js`** — 单一后端文件 (Express.js + SQLite3)，包含所有 API 路由、相似度算法、验证逻辑
- **`public/`** — 前端静态资源 (SPA 架构)
  - `app.js` — 前端核心：指纹采集、UI 交互、深色/浅色主题切换
  - `index.html` / `style.css` — 页面与样式（CSS 变量系统支持双主题）
  - `lib/fingerprintjs.min.js` — FingerprintJS V4 本地副本
- **`test/`** — 单元测试 (`server-utils.test.js`)
- **`test-fingerprint.js`** — Puppeteer 冒烟测试（已加入 .gitignore）
- **`fingerprints.db`** — SQLite 数据库，开发时自动创建（已加入 .gitignore）

### server.js 模块化设计

`server.js` 底部通过 `module.exports` 导出核心函数供测试使用，并使用 `require.main === module` 守卫来控制服务器启动，使测试能 require 此文件而不会启动监听。

导出的核心函数：`generateMathCaptcha`, `verifyMathCaptcha`, `calculateMultiFingerprintSimilarity`, `calculateFingerprintJSSimilarity`, `calculateCanvasSimilarity`, `calculateWebGLSimilarity`, `calculateAudioSimilarity`, `calculateFontsSimilarity`, `calculateHardwareSimilarity`, `calculateCustomSimilarity`, `calculateArraySimilarity`, `hashString`, `findChangedComponents`

### 数据库结构

- **fingerprints 表**: `visitor_id`, `components` (JSON), `linked_user_id`, 多重指纹字段 (`canvas_fingerprint`, `webgl_fingerprint`, `audio_fingerprint`, `fonts_fingerprint`, `hardware_fingerprint`, `custom_fingerprint`), `created_at`, `last_seen`
- **accounts 表**: `username`, `password_hash`, `created_at`, `last_login`

## 核心逻辑

### 指纹采集流程

前端 `app.js` 使用 FingerprintJS V4 采集基础指纹，另外自行采集 7 种指纹（Canvas、WebGL、音频、字体、插件、硬件、自定义），全部通过 `POST /api/fingerprint` 提交到后端。

### 指纹比对与相似度算法

**核心函数**: `calculateMultiFingerprintSimilarity()` — 多层次加权计算：
- FingerprintJS V4: 40% | Canvas: 20% | WebGL: 15% | 音频: 10% | 字体: 10% | 硬件: 5% | 自定义: 5%

**FingerprintJS 内部比对** (`calculateFingerprintJSSimilarity`):
- 重要组件 (canvas, webgl, audio, fonts 等) 占 70%，一般组件占 30%
- 自动忽略易变动组件 (viewport, timezone) 和 session 相关组件 (localStorage, sessionStorage)

**登录 vs 未登录**:
- 已登录：指纹关联到 `linked_user_id`，更新时计算相似度
- 未登录：与数据库所有指纹比对，返回前 5 个最相似用户（≥ 20%）

### 相似度阈值

- 显示相似度: ≥ 20%（未登录用户比对）
- 高相似度警告: < 90%（已登录用户指纹变更）
- 可能关联到用户: ≥ 70%（`/api/identify` 端点）

### API 端点

- **指纹**: `POST /api/fingerprint`（核心）, `GET /api/fingerprints`, `GET /api/debug/fingerprint/:id`
- **验证**: `GET /api/captcha`, `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`
- **统计**: `GET /api/stats`, `GET /api/identify`

## 重要实现细节

### Session 配置 (Render 部署适配)

`resave: true`, `saveUninitialized: true`, `cookie.secure: false` — 这些设置是为了适配 Render 部署环境，非本地开发的最佳实践。Cookie 有效期 24 小时。

### 验证码系统

自制数学 CAPTCHA（加减乘运算），答案存储在 session 中。注册和登录都需要通过验证码。

### 主题切换

前端使用 CSS 变量系统支持深色/浅色主题，用户偏好通过 localStorage 持久化。

## 部署

- 环境变量: `PORT` (默认 3000), `SESSION_SECRET`
- 数据库: SQLite 文件式，部署时需持久化存储
- 启动: `npm start`，绑定 `0.0.0.0`

## 编码惯例

- 4 空格缩进，单引号，分号结尾
- 使用 `async/await` 风格
- 中文 commit message，格式如：`修正相似度计算问题：1) 调整阈值 2) 更新测试`
- UI 文案使用繁体中文
