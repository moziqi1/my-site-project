# 技术架构文档

## 1. 架构设计

```mermaid
graph LR
    A[用户浏览器] --> B[Cloudflare CDN]
    B --> C[静态资源]
    C --> D[index.html]
    C --> E[CSS文件]
    C --> F[JS文件]
    C --> G[课程详情页]
```

### 架构说明
- **前端**：纯静态站点，无需后端服务
- **部署**：直接部署到 Cloudflare Pages
- **数据**：页面内容直接写在 HTML 中，无需数据库

## 2. 技术选型

| 类别 | 技术 | 说明 |
|-----|-----|------|
| 结构 | HTML5 | 语义化标签 |
| 样式 | CSS3 | CSS Variables、FLEX、Grid |
| 交互 | Vanilla JavaScript | 原生JS，无依赖 |
| 图标 | Emoji | 跨平台，无需额外资源 |
| 字体 | Google Fonts | Noto Sans SC |

## 3. 路由定义

| 路由 | 页面 | 说明 |
|-----|-----|-----|
| / | index.html | 首页-个人简介与课程列表 |
| /courses/python.html | Python基础详情页 | Python基础课程内容 |
| /courses/data-analysis.html | 数据分析技术详情页 | 数据分析技术课程内容 |
| /courses/data-collection.html | 数据采集与处理详情页 | 数据采集与处理课程内容 |
| /courses/supply-chain.html | 供应链数据分析详情页 | 供应链数据分析课程内容 |
| /courses/database.html | 数据库原理与应用详情页 | 数据库原理与应用课程内容 |

## 4. 文件结构

```
/
├── index.html                    # 首页
├── css/
│   └── style.css                 # 全局样式文件
├── js/
│   └── main.js                   # 交互逻辑文件
└── courses/                      # 课程详情页目录
    ├── python.html               # Python基础
    ├── data-analysis.html        # 数据分析技术
    ├── data-collection.html      # 数据采集与处理
    ├── supply-chain.html         # 供应链数据分析
    └── database.html             # 数据库原理与应用
```

## 5. 组件设计

### 5.1 通用组件

| 组件 | 说明 |
|-----|-----|
| Header | 页面顶部导航栏，包含返回首页链接 |
| Hero | 大标题区域，展示个人信息 |
| CourseCard | 课程卡片，展示课程图标、名称、简介 |
| ChapterList | 章节列表，手风琴展开/收起 |
| Footer | 页脚，包含版权信息 |

### 5.2 CSS 变量定义

```css
:root {
    --color-primary: #1a365d;
    --color-secondary: #f7fafc;
    --color-accent: #38b2ac;
    --color-text: #2d3748;
    --color-text-light: #718096;
    --shadow-card: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
    --radius-card: 12px;
    --transition-default: 0.3s ease;
}
```

## 6. 部署方案

- **平台**：Cloudflare Pages
- **构建命令**：无（纯静态）
- **输出目录**：/（根目录）
- **自定义域名**：可配置
