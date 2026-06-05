# 📋 图标库管理系统 — 配置详情

> 详细记录图标库系统的架构、配置和部署信息，供开发和维护参考。

---

## 🏗️ 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                    图标库管理系统架构                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────┐    ┌──────────────────────────────────┐  │
│   │   浏览器     │───▶│   Docker 容器: iconlib          │  │
│   │  (客户端)    │    │   ┌─────────────────────────┐   │  │
│   └─────────────┘    │   │  Python Flask 应用       │   │  │
│                      │   │  - RESTful API           │   │  │
│                      │   │  - 文件上传处理          │   │  │
│                      │   │  - 图标分类管理          │   │  │
│                      │   └─────────────────────────┘   │  │
│                      │          │                        │  │
│                      │   ┌──────┴──────┐                 │  │
│                      │   │  SQLite DB  │                 │  │
│                      │   │  图标元数据  │                 │  │
│                      │   └─────────────┘                 │  │
│                      │          │                        │  │
│                      │   ┌──────┴──────┐                 │  │
│                      │   │  icons/     │                 │  │
│                      │   │  图标文件    │                 │  │
│                      │   └─────────────┘                 │  │
│                      └──────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛠️ 技术栈

| 组件 | 技术 | 说明 |
|------|------|------|
| **后端** | Python 3.x + Flask | 轻量级 Web 框架 |
| **数据库** | SQLite | 本地文件数据库 |
| **存储** | 本地文件系统 | 图标文件存储 |
| **部署** | Docker + Docker Compose | 容器化部署 |
| **认证** | 密码认证 | 基于会话的认证 |

---

## 📦 Docker 配置详解

### 容器配置
```yaml
# docker-compose.yml
services:
  iconlib:
    container_name: iconlib
    image: iconlib
    command: python app.py
    environment:
      - PYTHONUNBUFFERED=1                    # 确保日志实时输出
      - ICONLIB_PASSWORD=${ICONLIB_PASSWORD}  # 访问密码（从 .env 读取）
    restart: unless-stopped
    ports:
      - "${PORT:-8050}:8050"                  # 端口映射
    volumes:
      - ./data:/app/data                      # 应用数据目录
      - ./iconlib.db:/app/iconlib.db          # SQLite 数据库
      - ./icons:/app/icons                    # 图标文件存储
```

### 环境变量
| 变量名 | 说明 | 默认值 | 必填 |
|--------|------|--------|------|
| `ICONLIB_PASSWORD` | 系统访问密码 | 无 | ✅ |
| `PORT` | 服务端口 | 8050 | ❌ |

---

## 📂 目录结构

```
/www/wwwroot/iconlib/
├── docker-compose.yml          # Docker Compose 配置文件
├── .env                        # 环境变量配置（不提交到 Git）
├── .env.example                # 环境变量模板
├── .gitignore                  # Git 忽略规则
├── LICENSE                     # MIT 许可证
├── README.md                   # 项目说明文档
├── REQUIREMENTS.md             # 配置详情文档（本文件）
├── iconlib.db                  # SQLite 数据库（已 gitignore）
├── data/                       # 应用数据目录
├── icons/                      # 图标文件存储（已 gitignore）
│   ├── *.png                   # 图标文件
│   └── ...
└── app.py                      # 主应用程序（如果存在）
```

---

## 🔐 认证与安全

### 认证机制
- **认证方式**：密码认证（会话保持）
- **会话管理**：基于 Flask Session
- **密码存储**：环境变量（不硬编码）

### 安全措施
1. **环境变量隔离**：敏感信息通过 `.env` 文件注入
2. **文件类型限制**：仅允许图片格式上传
3. **文件大小限制**：防止大文件上传攻击
4. **Git 忽略**：敏感文件已加入 `.gitignore`

---

## 🌐 访问配置

### 本地访问
```
http://localhost:8050
```

### 局域网访问
```
http://[服务器IP]:8050
```

### 反向代理配置（可选）
```nginx
# Nginx 配置示例
server {
    listen 80;
    server_name iconlib.example.com;

    location / {
        proxy_pass http://localhost:8050;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

---

## 🔌 API 接口文档

### 图标管理

| 接口 | 方法 | 说明 |
|------|------|------|
| `/api/icons` | GET | 获取图标列表 |
| `/api/icons` | POST | 上传新图标 |
| `/api/icons/:id` | DELETE | 删除指定图标 |

### 分类管理

| 接口 | 方法 | 说明 |
|------|------|------|
| `/api/categories` | GET | 获取分类列表 |

### 查询参数
```
GET /api/icons?category=xxx&search=xxx&page=1&limit=20
```
- `category` — 分类筛选
- `search` — 搜索关键词
- `page` — 页码
- `limit` — 每页数量

---

## 📊 数据库设计

### 图标表 (icons)
```sql
CREATE TABLE icons (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    filename TEXT NOT NULL,
    category TEXT,
    tags TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### 分类表 (categories)
```sql
CREATE TABLE categories (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL UNIQUE,
    count INTEGER DEFAULT 0
);
```

---

## 🔧 运维操作

### 启动服务
```bash
cd /www/wwwroot/iconlib
docker compose up -d
```

### 停止服务
```bash
docker compose down
```

### 查看日志
```bash
docker logs -f iconlib
```

### 重启服务
```bash
docker compose restart
```

### 进入容器
```bash
docker exec -it iconlib /bin/sh
```

---

## 💾 数据备份

### 备份数据库
```bash
cp /www/wwwroot/iconlib/iconlib.db /path/to/backup/iconlib_$(date +%Y%m%d).db
```

### 备份图标文件
```bash
tar czf /path/to/backup/icons_$(date +%Y%m%d).tar.gz -C /www/wwwroot/iconlib icons/
```

### 完整备份
```bash
tar czf /path/to/backup/iconlib_full_$(date +%Y%m%d).tar.gz \
  -C /www/wwwroot/iconlib \
  iconlib.db icons/ data/ .env
```

### 恢复备份
```bash
tar xzf /path/to/backup/iconlib_full_YYYYMMDD.tar.gz -C /www/wwwroot/iconlib/
docker compose restart
```

---

## 🐛 故障排查

### 常见问题

#### 1. 容器无法启动
```bash
# 查看错误日志
docker logs iconlib

# 检查端口占用
lsof -i :8050

# 检查配置文件
docker compose config
```

#### 2. 无法访问服务
```bash
# 检查容器状态
docker ps | grep iconlib

# 检查端口映射
docker port iconlib

# 测试本地访问
curl http://localhost:8050
```

#### 3. 数据库错误
```bash
# 检查数据库文件权限
ls -la iconlib.db

# 修复数据库
sqlite3 iconlib.db "PRAGMA integrity_check;"
```

#### 4. 图标上传失败
```bash
# 检查 icons 目录权限
ls -la icons/

# 检查磁盘空间
df -h
```

---

## 📈 性能优化

### 1. 文件存储优化
- 定期清理未使用的图标
- 考虑使用 CDN 加速图标访问

### 2. 数据库优化
```bash
# 定期清理数据库碎片
sqlite3 iconlib.db "VACUUM;"
```

### 3. Docker 优化
```yaml
# 限制容器资源
services:
  iconlib:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
```

---

## 🔄 升级流程

### 1. 备份当前版本
```bash
cd /www/wwwroot/iconlib
docker compose down
cp iconlib.db iconlib.db.backup
```

### 2. 拉取最新代码
```bash
git pull origin main
```

### 3. 重建并启动
```bash
docker compose build --no-cache
docker compose up -d
```

### 4. 验证服务
```bash
curl http://localhost:8050
docker logs -f iconlib
```

---

## 📝 版本记录

| 版本 | 日期 | 说明 |
|------|------|------|
| v1.0 | 2026-06-05 | 初始版本，基础图标管理功能 |

---

## 📞 技术支持

如有问题，请在 [GitHub Issues](https://github.com/YanXudd/iconlib/issues) 中反馈。

---

*文档生成时间：2026-06-05*
*维护者：YanXudd*