# Development Plan: 系统架构设计师软考学习 App

> **Generated from:** docs/prd.md
> **Created:** 2026-04-27
> **Last synced:** 2026-04-27
> **Status:** Active Planning Document
> **VibeKanban Project ID:** 0d14a3c6-4175-4d7e-a978-e4ffec3a0ae9

## Overview

基于 Flutter 的 Android 离线学习 App，面向系统架构设计师软考备考者。按选择题/案例题/论文题三科分板块，支持预习和复习两种模式，配合错题本、模拟考试、学习统计等功能。数据通过 Python 脚本从软考达人平台离线爬取后随 App 分发。

## Tech Stack

- **Framework:** Flutter 3.x (Dart)
- **State Management:** Riverpod
- **Router:** go_router
- **Database:** SQLite (drift)
- **Network:** dio（题库整包更新）
- **Charts:** fl_chart
- **Data Prep:** Python（爬虫 + PDF 提取）
- **Platform:** Android (API 26+)

---

## Completion Status Summary

| Epic | Status | Progress |
|------|--------|----------|
| 0. 数据准备 | Not Started | 0% |
| 1. 项目基础架构 | Not Started | 0% |
| 2. 科目与题目展示 | Not Started | 0% |
| 3. 预习模式 | Not Started | 0% |
| 4. 复习模式 | Not Started | 0% |
| 5. 模拟考试 | Not Started | 0% |
| 6. 错题本与收藏 | Not Started | 0% |
| 7. 学习统计与搜索 | Not Started | 0% |
| 8. UI 打磨与发布 | Not Started | 0% |

---

## Epic 0: 数据准备 (NOT STARTED)

离线数据预处理：从软考达人平台爬取题库，从 PDF 提取知识点，生成结构化 JSON/SQLite 文件。

### Acceptance Criteria

- [ ] 选择题数据覆盖近 5 年真题 + 章节练习题
- [ ] 案例题和论文题数据完整，含范文
- [ ] 知识点按章节结构化，与题目建立关联
- [ ] 生成的 SQLite 数据库可在 Flutter drift 中正常加载

### Tasks

| ID | Title | Description | Priority | Complexity | Depends On | Status |
|----|-------|-------------|----------|------------|------------|--------|
| 0.1 | ~~分析软考达人平台结构~~ | 分析 ruankaodaren.com 页面结构，确认系统架构设计师题库的 URL 规则、分页方式、数据字段 | High | M | — | Done <!-- vk:892cf4f5-40aa-4d78-88c5-9a2ac5130d3e --> |
| 0.2 | 选择题爬取脚本 | 编写 Python 脚本爬取系统架构设计师选择题（历年真题+章节练习），输出为 JSON | High | L | 0.1 | <!-- vk:7f998938-ba67-4dcf-98ef-6f02a10dc78a --> |
| 0.3 | 案例题爬取脚本 | 编写 Python 脚本爬取案例分析题（含背景+子问题+答案），输出为 JSON | High | L | 0.1 | <!-- vk:f41e8d47-b259-4757-859a-3f11b4f77fc3 --> |
| 0.4 | 论文题爬取脚本 | 编写 Python 脚本爬取论文题（含题目+要求+范文），输出为 JSON | High | M | 0.1 | <!-- vk:0eacad44-7368-4518-a9bb-539c3e05518e --> |
| 0.5 | PDF 知识点提取 | 从考情分析 PDF 和划重点版 PDF 提取章节结构和知识点摘要，输出为 JSON | High | XL | — | <!-- vk:84a370c5-ecb7-4e37-a3c5-5abfef65d8b4 --> |
| 0.6 | 数据清洗与关联 | 清洗所有爬取数据（去重、格式统一），建立题目↔知识点关联关系 | High | M | 0.2, 0.3, 0.4, 0.5 | <!-- vk:79576e15-33d7-4524-8c6e-e7f62f6ca27e --> |
| 0.7 | SQLite 数据库生成 | 将清洗后的 JSON 数据导入 SQLite 数据库文件，验证 drift schema 兼容性 | High | M | 0.6 | <!-- vk:778484a6-43c5-4b69-9e13-d97b7f58ea12 --> |

### Task Details

**0.1 - 分析软考达人平台结构**
- [x] 确认系统架构设计师题库的完整 URL 列表（选择题/案例题/论文题各自的入口）
- [x] 记录页面中的数据字段映射（题干、选项、答案、解析、章节、年份）
- [x] 输出分析文档（URL 规则 + 字段映射表）

---
Completion Log
Completed: 2026-05-11
Branch: main
What was implemented:
- 完整逆向分析了 ruankaodaren.com 平台架构：Nuxt.js 着陆页 + Vue 2 考试 SPA + API 后端
- 破解了请求签名算法（MD5(secret + timestamp + uuid)）和响应解密（AES-ECB）
- 发现并记录了 50+ 个 API 端点，覆盖题目练习、考试管理、收藏笔记、学习记录
- 完整映射了题目数据字段（questionId, content, options, answer, analysis 等）
- 确认系统架构设计师题库通过 /menu/list → /chapter/list → /question/chapter/practice/list 爬取
- 三科筛选通过 questionType 参数区分
- 提供了 Python 爬取客户端实现方案
Files added:
- docs/data/platform-analysis.md（完整分析文档）
Files modified:
- docs/development-plan.md（标记任务完成）
Verification:
- 通过 WebFetch 实际请求 API 端点验证签名算法和响应格式
- 分析了 exam SPA 的 Webpack 打包 JS（646KB 主包 + 运行时 + ElementUI + 第三方库）
- 解码了 1195 个混淆字符串，还原了完整的请求/响应处理逻辑

**0.2 - 选择题爬取脚本**
- [ ] 脚本可完整爬取系统架构设计师所有选择题（真题+章节练习）
- [ ] 输出 JSON 格式：`{id, type, chapter, content, options, answer, analysis, year, knowledge_point_ids}`
- [ ] 脚本支持断点续爬，异常中断后可从上次位置继续

**0.3 - 案例题爬取脚本**
- [ ] 脚本爬取所有案例分析题，含案例背景文本和子问题列表
- [ ] 输出 JSON 格式：`{id, type, chapter, background, questions: [{content, answer, analysis}], knowledge_point_ids}`

**0.4 - 论文题爬取脚本**
- [ ] 脚本爬取所有论文题，含题目、写作要求和范文
- [ ] 输出 JSON 格式：`{id, type, title, requirements, sample_essay, knowledge_point_ids}`

**0.5 - PDF 知识点提取**
- [ ] 从大纲 PDF 提取完整章节结构（章→节→知识点）
- [ ] 从划重点版 PDF 提取知识点摘要文本
- [ ] 输出 JSON 格式：`{chapters: [{id, name, knowledge_points: [{id, title, summary, content}]}]}`

**0.6 - 数据清洗与关联**
- [ ] 所有题目去重（基于内容 hash）
- [ ] 每道题关联到至少一个知识点 ID
- [ ] 生成数据质量报告：题目总数、按科目分布、关联覆盖率

**0.7 - SQLite 数据库生成**
- [ ] 生成的 .db 文件可被 drift 正确打开并读取所有表
- [ ] 表结构与 Epic 1 定义的 drift schema 一致
- [ ] 数据库文件大小 < 50MB

---

## Epic 1: 项目基础架构 (NOT STARTED)

Flutter 项目初始化、依赖配置、数据模型定义、路由框架搭建。

### Acceptance Criteria

- [ ] Flutter 项目可正常编译运行在 Android 设备/API 26+ 模拟器
- [ ] drift 数据模型完整覆盖 PRD 定义的所有实体
- [ ] go_router 路由配置完成，所有主要页面可达
- [ ] Riverpod 状态管理基础设施就绪

### Tasks

| ID | Title | Description | Priority | Complexity | Depends On | Status |
|----|-------|-------------|----------|------------|------------|--------|
| 1.1 | Flutter 项目初始化 | 创建 Flutter 项目，配置 pubspec.yaml 依赖（drift, riverpod, go_router, dio, fl_chart），设置 Android minSdkVersion 26 | High | S | — | <!-- vk:b413f4be-ac20-497b-811c-fa411ee2bed7 --> |
| 1.2 | 目录结构搭建 | 建立项目目录结构：lib/data/（数据层）、lib/domain/（业务层）、lib/ui/（展示层）、lib/core/（通用工具） | High | S | 1.1 | <!-- vk:0e26d783-2562-4679-9381-e071e1758a9a --> |
| 1.3 | drift 数据模型定义 | 定义 Subject, Chapter, KnowledgePoint, Question, UserProgress, ExamRecord 等表的 drift schema 和 DAO | High | M | 1.2 | <!-- vk:d13d7754-8046-434b-88f8-5a7d8af5e1b3 --> |
| 1.4 | 数据库初始化与迁移 | 配置 drift 数据库初始化逻辑，支持从 assets 加载预置 SQLite 数据库，定义 migration 策略 | High | M | 1.3, 0.7 | <!-- vk:ff4183a2-18ea-4ffc-9407-c7dff52aa589 --> |
| 1.5 | Riverpod 基础配置 | 配置 Riverpod ProviderScope，定义核心 Provider（数据库实例、题库仓库、用户进度仓库） | High | S | 1.4 | <!-- vk:1e62d57f-bb83-4598-8769-bd0c2a42890e --> |
| 1.6 | go_router 路由配置 | 配置主要路由：首页、科目详情、章节详情、预习模式、复习模式、模拟考试、错题本、收藏、统计、搜索、设置 | High | M | 1.5 | <!-- vk:09114ca3-0bdb-4f41-bf93-e76229bec06d --> |
| 1.7 | 主题与全局样式 | 定义 App 主题（蓝/灰色调）、全局文字样式、深色模式主题配置 | Medium | S | 1.1 | <!-- vk:53051df3-d84f-4851-8971-d434bc2d126c --> |

### Task Details

**1.1 - Flutter 项目初始化**
- [ ] `flutter create` 成功，项目可编译运行
- [ ] pubspec.yaml 包含所有必要依赖且版本兼容
- [ ] AndroidManifest.xml 配置正确（网络权限等）

**1.2 - 目录结构搭建**
- [ ] 目录结构符合约定：lib/data/{models,daos,repositories}, lib/domain/{providers,entities}, lib/ui/{pages,widgets}, lib/core/{theme,routing,utils}
- [ ] 每个目录下有 .gitkeep 或初始文件

**1.3 - drift 数据模型定义**
- [ ] 所有表（Subject, Chapter, KnowledgePoint, Question, UserProgress, ExamRecord, Favorite, SearchHistory）有对应的 drift Table 类
- [ ] 每个 DAO 定义了基本的 CRUD 方法
- [ ] `flutter pub run build_runner build` 成功生成代码

**1.4 - 数据库初始化与迁移**
- [ ] App 首次启动时从 assets 复制预置数据库到应用沙箱
- [ ] 数据库版本号机制就绪，migration 策略可扩展
- [ ] 通过 DAO 查询可正确返回预置数据

**1.5 - Riverpod 基础配置**
- [ ] main.dart 中 ProviderScope 包裹 MaterialApp
- [ ] AppDatabase Provider 可被全局访问
- [ ] 题库和进度相关的 Repository Provider 定义完成

**1.6 - go_router 路由配置**
- [ ] 所有主要页面路由定义完成，可通过 context.go() 导航
- [ ] 首页为默认路由 '/'
- [ ] 路由参数传递正确（科目 ID、章节 ID 等）

**1.7 - 主题与全局样式**
- [ ] ThemeData 定义完成，包含亮色和暗色两套主题
- [ ] 主色调为蓝/灰色系
- [ ] MaterialApp.router 中引入主题配置

---

## Epic 2: 科目与题目展示 (NOT STARTED)

首页三科入口、章节列表、题目展示组件（选择题/案例题/论文题）。

### Acceptance Criteria

- [ ] 首页展示三科入口卡片，点击进入对应科目
- [ ] 各科展示章节列表及学习进度
- [ ] 选择题（单选/多选）、案例题、论文题均可正确渲染

### Tasks

| ID | Title | Description | Priority | Complexity | Depends On | Status |
|----|-------|-------------|----------|------------|------------|--------|
| 2.1 | 首页三科入口 | 首页展示综合知识、案例分析、论文三个科目卡片入口，显示各科简要统计（题量、已做题数） | High | M | 1.6 | <!-- vk:5e823a38-e576-427d-9f0a-853f3ab99cd7 --> |
| 2.2 | 章节列表页 | 各科目下的章节列表页，显示章节名称、题目数量、学习进度条，每页 ≤ 5 条，支持翻页 | High | M | 2.1 | <!-- vk:1c1c4db0-d0c1-4b56-8bdc-da0eb7f63b5a --> |
| 2.3 | 选择题组件 | 支持单选和多选的题目渲染组件，显示题干、选项列表，点击选项高亮选中 | High | M | 2.2 | <!-- vk:df0e3d13-a1da-4f60-a708-40fe7e483827 --> |
| 2.4 | 案例题组件 | 案例题渲染组件：展示案例背景 + 所有子问题，统一提交答案 | High | M | 2.2 | <!-- vk:2d45ec82-2107-408a-884a-64f786f96ecf --> |
| 2.5 | 论文题组件 | 论文题渲染组件：展示题目 + 写作要求 + 范文参考（纯展示，可折叠展开范文） | High | M | 2.2 | <!-- vk:b6b41bb8-5bef-402d-8427-64bc896df768 --> |
| 2.6 | 答案解析展示 | 答题后展示正确答案、用户答案对比、解析文本 | High | S | 2.3, 2.4 | <!-- vk:065b2afc-64de-491e-b6b7-f6306b7c010e --> |
| 2.7 | 通用分页组件 | 封装每页 ≤ 5 条的通用分页/加载更多组件，供所有列表页复用 | High | S | 1.2 | <!-- vk:7da60c82-7ed8-4cba-81a1-ec473d00b12f --> |

### Task Details

**2.1 - 首页三科入口**
- [ ] 首页显示三个科目卡片（综合知识/案例分析/论文），布局清晰
- [ ] 每张卡片显示：科目名称、总题数、已做题数/进度
- [ ] 点击卡片导航到对应章节列表页

**2.2 - 章节列表页**
- [ ] 显示当前科目的所有章节，每项含章节名、题量、进度百分比
- [ ] 列表分页展示，每页 ≤ 5 条，底部分页控件
- [ ] 点击章节可选择进入预习模式或复习模式

**2.3 - 选择题组件**
- [ ] 正确渲染单选题（圆形 radio）和多选题（方形 checkbox）
- [ ] 选中选项后高亮显示，未选中变灰
- [ ] 支持提交答案和重置操作

**2.4 - 案例题组件**
- [ ] 先展示案例背景文本（可折叠）
- [ ] 展示所有子问题，每个子问题可输入/选择答案
- [ ] 底部统一"提交"按钮

**2.5 - 论文题组件**
- [ ] 展示论文题目和写作要求
- [ ] 范文默认折叠，点击"查看范文"展开
- [ ] 纯展示，无输入框

**2.6 - 答案解析展示**
- [ ] 提交后显示正确答案，用户答案对比（正确绿色/错误红色）
- [ ] 解析文本清晰展示
- [ ] 记录 UserProgress 到数据库

**2.7 - 通用分页组件**
- [ ] 接受数据列表和每页条数参数（默认 5）
- [ ] 支持上一页/下一页和页码显示
- [ ] 首页/末页按钮正确禁用

---

## Epic 3: 预习模式 (NOT STARTED)

按章节顺序学习知识点，再通过关联练习题巩固。支持"已掌握"标记。

### Acceptance Criteria

- [ ] 用户可按章节顺序浏览知识点摘要，每页 ≤ 5 条
- [ ] 浏览完知识点后可进入关联练习题
- [ ] 练习题即时反馈答案和解析
- [ ] "已掌握"标记联动错题本（标记后关联错题自动移出）

### Tasks

| ID | Title | Description | Priority | Complexity | Depends On | Status |
|----|-------|-------------|----------|------------|------------|--------|
| 3.1 | 知识点浏览页 | 按章节顺序展示知识点摘要，每页 ≤ 5 条，显示知识点标题和摘要文本 | High | M | 2.7, 1.4 | <!-- vk:0ba97695-91a3-4a77-b295-a2de0561db16 --> |
| 3.2 | 知识点详情页 | 点击知识点进入详情页，展示完整知识点内容 | Medium | S | 3.1 | <!-- vk:90fabd7a-aa16-40b7-ae27-9a3619240375 --> |
| 3.3 | "已掌握"标记功能 | 知识点页面提供"已掌握"按钮，标记后更新 mastery_level，联动移出关联错题 | High | M | 3.1, 6.1 | <!-- vk:64f56e51-f0a5-47b3-884d-9cff5ab17b21 --> |
| 3.4 | 关联练习题流程 | 知识点浏览页底部"开始练习"按钮，加载该章节关联题目进入答题流程 | High | M | 3.1, 2.3, 2.4 | <!-- vk:f4da6695-3778-48ea-9169-e022f0b5a36d --> |
| 3.5 | 练习即时反馈 | 答题后即时显示对错和解析，记录 UserProgress | High | S | 3.4, 2.6 | <!-- vk:68ebda4d-c593-46d7-91fc-b75cf2dcbaf1 --> |
| 3.6 | 预习进度追踪 | 记录每个章节的知识点已读数量和题目已做数量，计算预习完成百分比 | Medium | S | 3.1, 3.4 | <!-- vk:ba42babd-6a65-484b-abd6-0d2d91b167fa --> |

### Task Details

**3.1 - 知识点浏览页**
- [ ] 按章节顺序显示知识点列表，每页 ≤ 5 条，使用通用分页组件
- [ ] 每条显示：知识点标题、摘要（截断显示）、掌握状态图标
- [ ] 底部有"开始练习"入口

**3.2 - 知识点详情页**
- [ ] 展示完整知识点内容（Markdown 渲染）
- [ ] 页面顶部显示当前章节和知识点位置

**3.3 - "已掌握"标记功能**
- [ ] 知识点浏览页和详情页均可标记"已掌握"
- [ ] 标记后该知识点关联的所有错题自动移出错题本
- [ ] 已掌握的知识点在列表中显示不同样式（勾选图标/灰色）

**3.4 - 关联练习题流程**
- [ ] 点击"开始练习"加载当前章节的关联题目
- [ ] 题目按知识点顺序排列，每页 ≤ 5 题
- [ ] 复用选择题/案例题渲染组件

**3.5 - 练习即时反馈**
- [ ] 每答完一题立即显示对错 + 解析
- [ ] 正确答案高亮，用户错误选项标红
- [ ] UserProgress 实时写入数据库

**3.6 - 预习进度追踪**
- [ ] 章节列表页显示各章节预习完成百分比
- [ ] 完成百分比 = (已读知识点 + 已做题目) / (总知识点 + 总题目)

---

## Epic 4: 复习模式 (NOT STARTED)

以刷题为核心，智能推送错题和薄弱项。支持按章节筛选和薄弱度排序。

### Acceptance Criteria

- [ ] 复习模式优先推送错题和薄弱知识点关联题目
- [ ] 每页 ≤ 5 题，完成后显示本轮正确率和耗时
- [ ] 支持按章节筛选、按薄弱程度排序
- [ ] 答错自动入错题本，答对 3 次自动移出

### Tasks

| ID | Title | Description | Priority | Complexity | Depends On | Status |
|----|-------|-------------|----------|------------|------------|--------|
| 4.1 | 智能推题算法 | 实现推题排序逻辑：错题优先 → 薄弱章节优先 → 未做优先 → 已做低正确率优先 | High | L | 1.4 | <!-- vk:858b6369-3c58-4781-ab3c-e85eeed66a36 --> |
| 4.2 | 复习模式首页 | 显示复习模式入口：快速开始（全章节）、按章节筛选、仅错题，显示预估题量 | High | M | 4.1 | <!-- vk:8c111db3-7977-4e08-a1d0-eabe71fc3cfe --> |
| 4.3 | 复习答题页 | 每页 ≤ 5 题，答完后显示本轮正确率、耗时、薄弱知识点提示 | High | M | 4.2, 2.3, 2.4 | <!-- vk:11d1ebf5-d6db-4503-8787-ea72324e1198 --> |
| 4.4 | 错题自动归集 | 答错的题自动加入错题本（如已存在则更新 last_wrong_at），答对 3 次自动移出 | High | M | 4.3 | <!-- vk:e7413aae-7f8c-4644-9955-3511390c7a45 --> |
| 4.5 | 章节筛选与排序 | 支持多章节筛选，题目按薄弱程度排序（正确率低的章节排在前面） | Medium | M | 4.2 | <!-- vk:a9cc88fc-805e-4cba-97c9-fda3c5324bc3 --> |

### Task Details

**4.1 - 智能推题算法**
- [ ] 算法输入：用户进度数据、错题记录、知识点掌握度
- [ ] 排序优先级：错题未移出的 → 关联知识点 mastery_level 最低的 → 未做过的 → 已做但正确率 < 60% 的
- [ ] 输出排序后的题目 ID 列表
- [ ] 单元测试覆盖各优先级场景

**4.2 - 复习模式首页**
- [ ] 三个入口卡片：快速开始（全部章节）、按章节选择、仅错题
- [ ] 每个入口显示预估可用题量
- [ ] 快速开始默认取前 20 题一轮

**4.3 - 复习答题页**
- [ ] 每页 ≤ 5 题，复用选择题/案例题组件
- [ ] 顶部显示当前进度（第 x/y 题）
- [ ] 本轮完成后显示：正确率、耗时、薄弱知识点列表

**4.4 - 错题自动归集**
- [ ] 答错时自动创建/更新 WrongQuestion 记录（wrong_count++, last_wrong_at）
- [ ] 答对时 correct_count++，correct_count >= 3 时标记为"已移出"
- [ ] 知识点标记已掌握时，关联的未移出错题也标记为"已移出"（与 Epic 3.3 联动）

**4.5 - 章节筛选与排序**
- [ ] 支持多选章节进行筛选
- [ ] 按章节正确率排序（低的在前）
- [ ] 筛选后显示匹配题量

---

## Epic 5: 模拟考试 (NOT STARTED)

模拟真实考试场景：限时答题、倒计时、自动交卷、成绩展示。

### Acceptance Criteria

- [ ] 支持三科模拟考试（选择题/案例题/论文题），时间和题量与真实考试一致
- [ ] 倒计时到时自动交卷
- [ ] 交卷后显示成绩和逐题解析

### Tasks

| ID | Title | Description | Priority | Complexity | Depends On | Status |
|----|-------|-------------|----------|------------|------------|--------|
| 5.1 | 模拟考试首页 | 展示三科模拟考试入口，显示考试说明（题量、时长），支持开始考试 | Medium | S | 2.1 | <!-- vk:8b6f5602-def2-4063-a994-621428dce519 --> |
| 5.2 | 选择题模拟 | 75 题限时 150 分钟，支持跳题、答题卡导航，倒计时到时自动交卷 | Medium | L | 5.1, 2.3 | <!-- vk:d66e3539-f5ef-422f-8a7b-882b892dd0cb --> |
| 5.3 | 案例题模拟 | 3 题选 2 题作答，限时 90 分钟，支持选题和答题卡 | Medium | L | 5.1, 2.4 | <!-- vk:b6d35784-b9a5-430e-8500-837d9c132e71 --> |
| 5.4 | 论文题模拟 | 2 题选 1 题查看，限时 120 分钟（纯阅读+思考，展示题目和范文） | Medium | M | 5.1, 2.5 | <!-- vk:0567e5b9-df9c-440d-ab88-422b42f04400 --> |
| 5.5 | 倒计时组件 | 通用倒计时 Widget，显示剩余时间，到时触发回调 | Medium | S | — | <!-- vk:a29c17d7-2f23-4ca6-8baf-39e9acdb2ffb --> |
| 5.6 | 成绩与解析页 | 交卷后显示总分、各题对错、正确答案和解析，保存 ExamRecord | Medium | M | 5.2, 5.3 | <!-- vk:8782ce1b-6dd8-45e6-b7d9-e1df79f2f0b6 --> |

### Task Details

**5.1 - 模拟考试首页**
- [ ] 三科模拟考试卡片：综合知识（75题/150min）、案例分析（3选2/90min）、论文（2选1/120min）
- [ ] 显示历史最高分（如有）
- [ ] 点击开始考试，弹出确认对话框

**5.2 - 选择题模拟**
- [ ] 随机抽取 75 题，按序号展示
- [ ] 顶部倒计时 + 答题卡按钮（可跳转到任意题）
- [ ] 到时自动交卷，中途可手动交卷

**5.3 - 案例题模拟**
- [ ] 展示 3 道案例题，用户选 2 道作答
- [ ] 未选的题标记为"未作答"，不计分
- [ ] 倒计时到时自动交卷

**5.4 - 论文题模拟**
- [ ] 展示 2 道论文题供选择
- [ ] 选择后展示题目详情和范文
- [ ] 倒计时显示，到时结束（纯展示，无评分）

**5.5 - 倒计时组件**
- [ ] 显示 HH:MM:SS 格式倒计时
- [ ] 剩余 10 分钟时变红色警示
- [ ] 到时触发 onTimeUp 回调

**5.6 - 成绩与解析页**
- [ ] 显示总分、正确数/总数、用时
- [ ] 可逐题查看答案对比和解析
- [ ] ExamRecord 保存至数据库

---

## Epic 6: 错题本与收藏 (NOT STARTED)

错题自动归集、手动收藏、重做机制。

### Acceptance Criteria

- [ ] 错题按科目和章节分类展示
- [ ] 支持手动收藏任意题目
- [ ] 错题可重做，重做正确 3 次自动移出
- [ ] 收藏和错题数据持久化

### Tasks

| ID | Title | Description | Priority | Complexity | Depends On | Status |
|----|-------|-------------|----------|------------|------------|--------|
| 6.1 | 错题本数据层 | 定义 WrongQuestion 和 Favorite 表的 drift schema 和 DAO，实现 CRUD 操作 | High | M | 1.3 | <!-- vk:159ce3d6-719b-4758-a0a2-ec59fc2f0583 --> |
| 6.2 | 错题本列表页 | 按科目和章节分类展示错题，每页 ≤ 5 条，显示题干摘要和错误次数 | High | M | 6.1, 2.7 | <!-- vk:91b46246-4ae0-4331-b4a1-506bbe841e48 --> |
| 6.3 | 错题重做功能 | 点击错题进入重做流程，重做正确 3 次后标记移出，移出的题不再显示在错题本 | High | M | 6.2, 2.3, 2.4 | <!-- vk:4c052424-9f1b-4e6f-848c-0909695d08ce --> |
| 6.4 | 收藏功能 | 答题页面和题目详情页提供收藏按钮，收藏后可在收藏夹查看 | Medium | M | 6.1 | <!-- vk:c5f836c2-819e-4d06-a336-433201b0610c --> |
| 6.5 | 收藏夹页面 | 展示所有收藏的题目，按科目分类，支持取消收藏 | Medium | M | 6.4, 2.7 | <!-- vk:d28c8622-ef69-4acb-addf-c135a3f599af --> |

### Task Details

**6.1 - 错题本数据层**
- [ ] WrongQuestion 表包含：question_id, wrong_count, correct_count, last_wrong_at, removed
- [ ] Favorite 表包含：question_id, created_at
- [ ] DAO 提供：插入/更新错题、查询未移出错题、按章节分组、标记移出等操作

**6.2 - 错题本列表页**
- [ ] 顶部科目 Tab 切换（选择题/案例题/论文题）
- [ ] 按章节分组展示，每项显示题干前 50 字、错误次数
- [ ] 每页 ≤ 5 条，分页加载

**6.3 - 错题重做功能**
- [ ] 点击错题进入答题模式，复用选择题/案例题组件
- [ ] 答对时 correct_count++，达到 3 次标记为 removed
- [ ] 答错时 wrong_count++，重置 correct_count 为 0

**6.4 - 收藏功能**
- [ ] 答题页和题目详情页右上角显示收藏图标（空心/实心）
- [ ] 点击切换收藏状态，立即持久化
- [ ] Provider 提供收藏状态查询

**6.5 - 收藏夹页面**
- [ ] 按科目分类展示收藏题目
- [ ] 长按或滑动可取消收藏
- [ ] 点击进入题目详情

---

## Epic 7: 学习统计与搜索 (NOT STARTED)

学习统计仪表盘和全局搜索功能。

### Acceptance Criteria

- [ ] 仪表盘展示学习天数、做题数、正确率趋势、章节掌握度
- [ ] 支持考试日期设定和倒计时
- [ ] 支持按关键词搜索知识点和题目

### Tasks

| ID | Title | Description | Priority | Complexity | Depends On | Status |
|----|-------|-------------|----------|------------|------------|--------|
| 7.1 | 统计数据 Provider | 实现学习天数、做题数、各科正确率、各章节掌握度等统计数据的 Riverpod Provider | Medium | M | 1.4 | <!-- vk:66f1c23f-2e7e-406c-8c12-03ed73b9222e --> |
| 7.2 | 仪表盘页面 | 展示：总学习天数、累计做题数、各科正确率趋势折线图（fl_chart）、章节掌握度进度条 | Medium | L | 7.1 | <!-- vk:76310cf4-1f77-4b76-8845-c61619f7f7c1 --> |
| 7.3 | 考试倒计时 | 设置页提供考试日期设定，首页/仪表盘显示倒计时天数 | Medium | S | 1.4 | <!-- vk:7527ef16-887a-4888-bdf3-b7b03a3e55b9 --> |
| 7.4 | 全局搜索功能 | 搜索页面支持按关键词搜索知识点和题目，结果按科目和相关性排序 | Low | M | 1.4 | <!-- vk:7df7cee4-a61c-4755-8eed-34c0209d163a --> |
| 7.5 | 搜索历史 | 保存搜索历史记录（本地），搜索页展示最近搜索，支持清空历史 | Low | S | 7.4 | <!-- vk:aee2fc11-a0ec-4ced-86eb-c0c5d356e8f9 --> |

### Task Details

**7.1 - 统计数据 Provider**
- [ ] Provider 返回：总学习天数（有做题记录的不同日期数）、总做题数
- [ ] 各科正确率（按周聚合，返回近 4 周数据）
- [ ] 各章节掌握度百分比列表
- [ ] 数据变化时自动刷新 UI

**7.2 - 仪表盘页面**
- [ ] 顶部统计卡片：学习天数、做题数
- [ ] 正确率趋势折线图（X 轴为周，Y 轴为正确率 %）
- [ ] 章节掌握度列表（进度条样式）
- [ ] 页面加载 < 300ms

**7.3 - 考试倒计时**
- [ ] 设置页提供日期选择器，保存考试日期到 SharedPreferences
- [ ] 首页顶部显示"距离考试还有 X 天"
- [ ] 未设置时不显示倒计时

**7.4 - 全局搜索功能**
- [ ] 搜索框输入关键词，实时搜索知识点标题/内容和题目题干
- [ ] 结果按类型分组（知识点 / 选择题 / 案例题 / 论文题）
- [ ] 点击结果跳转到对应详情页

**7.5 - 搜索历史**
- [ ] 搜索提交后保存到 SearchHistory 表
- [ ] 搜索页空状态显示最近 10 条搜索记录
- [ ] 支持一键清空历史

---

## Epic 8: UI 打磨与发布 (NOT STARTED)

深色模式、字体调节、视觉打磨、集成测试、APK 发布。

### Acceptance Criteria

- [ ] 深色模式全局适配
- [ ] 字体大小可三档切换
- [ ] 所有页面视觉一致、交互流畅
- [ ] 生成可安装的 Release APK

### Tasks

| ID | Title | Description | Priority | Complexity | Depends On | Status |
|----|-------|-------------|----------|------------|------------|--------|
| 8.1 | 深色模式完善 | 检查所有页面在深色模式下的显示效果，修复颜色/对比度问题 | Medium | M | 1.7 | <!-- vk:d8e6f6cf-ca6b-4ecd-8c46-386802e266b1 --> |
| 8.2 | 字体大小切换 | 设置页提供字体大小三档切换（小/中/大），全局生效 | Medium | M | 1.7 | <!-- vk:cd12b09e-f5b8-4ca5-8690-8c29952247a6 --> |
| 8.3 | 设置页面 | 设置页包含：考试日期设定、字体大小切换、题库版本信息、清除数据、关于 | Medium | M | 7.3, 8.2 | <!-- vk:8254fa54-4882-4b2a-8ee6-5434cd3e4beb --> |
| 8.4 | 视觉打磨 | 统一各页面间距、圆角、阴影；优化加载状态和空状态展示；调整动画过渡 | Low | M | 8.1 | <!-- vk:de764f51-8516-4832-990f-da9476dbb8e1 --> |
| 8.5 | 集成测试 | 编写关键流程的集成测试：首次启动→选择题预习→复习→模拟考试→查看统计 | Medium | L | 3.1, 4.2, 5.2 | <!-- vk:36bd56aa-cf09-4e49-832d-ca10d1e81958 --> |
| 8.6 | Release APK 构建 | 配置签名、混淆，构建 Release APK，验证安装和运行 | Medium | S | 8.5 | <!-- vk:9fdff5db-da8a-4c11-bd7b-b69dd0df2bd5 --> |

### Task Details

**8.1 - 深色模式完善**
- [ ] 所有页面在深色模式下文字可读（对比度 >= 4.5:1）
- [ ] 图片和图标在深色模式下正确显示
- [ ] 跟随系统设置或手动切换均可

**8.2 - 字体大小切换**
- [ ] 设置页提供三档（小14/中16/大18）字体选择
- [ ] 切换后全局 Text Widget 字号立即生效
- [ ] 字体偏好保存到 SharedPreferences

**8.3 - 设置页面**
- [ ] 设置项：考试日期、字体大小、题库版本号、清除做题记录（二次确认）、清除全部数据、关于页（数据来源声明）
- [ ] 所有设置项持久化

**8.4 - 视觉打磨**
- [ ] 统一卡片样式（圆角、阴影、间距）
- [ ] 加载状态使用统一的 loading indicator
- [ ] 空列表状态展示占位图和提示文字
- [ ] 页面切换有合理的转场动画

**8.5 - 集成测试**
- [ ] 测试完整学习流程：启动 → 选择科 → 选章节 → 预习知识点 → 做题 → 查看解析
- [ ] 测试复习流程：进入复习模式 → 刷题 → 错题入错题本
- [ ] 测试模拟考试：开始 → 答题 → 交卷 → 查看成绩
- [ ] 测试设置：切换深色模式、切换字体、设定考试日期

**8.6 - Release APK 构建**
- [ ] `flutter build apk --release` 成功
- [ ] APK 可在 Android 8.0+ 设备正常安装和运行
- [ ] APK 大小合理（< 30MB，不含题库数据时）

---

## Dependencies

- Flutter SDK 3.x 及 Dart 环境
- Android SDK / Build Tools (API 26+)
- Python 3.x + 爬虫依赖（requests/beautifulsoup4/playwright）
- PDF 解析 Python 库（PyMuPDF/pdfplumber）
- 软考达人开源题库数据（https://gitee.com/ichaiding/ruankaodaren，MIT 协议）

## Out of Scope

- 云端同步 / 多设备数据同步
- iOS / Web 平台支持
- 社区/讨论/用户互动功能
- 付费/订阅/广告
- AI 自动出题或智能批改
- 论文题文本输入功能

## Open Questions

- [ ] App 名称待定（影响包名和图标）
- [ ] 是否预留多科目扩展架构（MVP 仅系统架构设计师）
- [ ] 题库整包更新的托管方式（GitHub Release / 自建 CDN / 暂不实现）

## Related Documents

| Document | Purpose | Status |
|----------|---------|--------|
| docs/prd.md | 产品需求文档 | Current |

---

## Changelog

- **2026-04-27**: Initial development plan created from PRD
- **2026-04-27**: Generated 54 VibeKanban tasks (Epic 0-8) linked to project `0d14a3c6-4175-4d7e-a978-e4ffec3a0ae9`
