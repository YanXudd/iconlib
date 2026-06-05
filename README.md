# 🎨 Icon Library — 图标库管理系统

一个简洁的图标库管理系统，用于存储、分类和管理图标资源。支持上传、搜索、分类筛选，适合个人或团队使用。

## ✨ 功能特性

- **图标管理** — 上传、删除、编辑图标信息
- **分类系统** — 自定义分类，支持多级分类
- **搜索功能** — 按名称、标签、分类搜索图标
- **批量操作** — 支持批量上传和删除
- **API 接口** — RESTful API，支持第三方集成
- **响应式设计** — 适配桌面和移动端

## 🛠️ 技术栈

- **后端** — Python + Flask
- **数据库** — SQLite
- **存储** — 本地文件系统
- **部署** — Docker + Docker Compose

## 📦 快速开始

### 1. 克隆仓库
```bash
git clone https://github.com/YanXudd/iconlib.git
cd iconlib
```

### 2. 配置环境变量
```bash
cp .env.example .env
# 编辑 .env 文件，设置访问密码
```

### 3. Docker 部署
```bash
docker compose up -d
```

访问 `http://localhost:8050` 即可使用。

## ⚙️ 环境变量说明

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `ICONLIB_PASSWORD` | 访问密码 | 必填 |
| `PORT` | 服务端口 | 8050 |

## 📁 项目结构

```
iconlib/
├── docker-compose.yml  # Docker Compose 配置
├── .env.example        # 环境变量模板
├── .gitignore          # Git 忽略规则
├── data/               # 应用数据目录
├── icons/              # 图标文件存储（已 gitignore）
└── iconlib.db          # SQLite 数据库（已 gitignore）
```

## 🔌 API 接口

### 获取图标列表
```
GET /api/icons?category=&search=&page=&limit=
```

### 上传图标
```
POST /api/icons
Content-Type: multipart/form-data

file: 图标文件
name: 图标名称
category: 分类
tags: 标签（逗号分隔）
```

### 删除图标
```
DELETE /api/icons/:id
```

### 获取分类列表
```
GET /api/categories
```

## 🔐 安全说明

- 访问需要密码认证
- 敏感配置通过环境变量注入
- 上传文件类型限制
- 文件大小限制

## 📊 数据库设计

### 图标表 (icons)
- `id` — 主键
- `name` — 图标名称
- `filename` — 文件名
- `category` — 分类
- `tags` — 标签
- `created_at` — 创建时间

### 分类表 (categories)
- `id` — 主键
- `name` — 分类名称
- `count` — 图标数量

## 🔧 自定义配置

### 修改端口
编辑 `.env` 文件：
```bash
PORT=9000
```

### 配置 HTTPS
建议使用 Nginx 反向代理，配置 SSL 证书。

### 数据备份
```bash
# 备份数据库和图标
tar czf iconlib-backup.tar.gz iconlib.db icons/ data/
```

## 📄 许可证

MIT License

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📞 联系方式

如有问题，请在 GitHub Issues 中反馈。
