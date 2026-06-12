# AI 创作者画廊 🎨

## 简介
一个 AI 图文分享社区网站，用户可以在平台上注册登录、上传自己用 AI 创作的图文作品，并为他人的作品点赞。

## 功能特性

- 📝 **注册 / 登录** — 用户注册新账号或登录已有账号，使用 JWT 进行身份认证
- 🖼️ **作品上传** — 登录用户可上传 AI 创作的图文作品（图片 + 故事文本）
- 👍 **点赞功能** — 用户可以为喜欢的作品点赞
- 🏠 **作品广场** — 以网格样式展示所有用户的作品

## 技术栈

- **后端：** Node.js + Express
- **数据库：** MongoDB
- **认证：** JWT（JSON Web Token）
- **前端：** 原生 HTML / CSS / JavaScript（基于"AI 梦境画板"改造）

## 数据模型

### 用户（User）
| 字段 | 类型 | 说明 |
|------|------|------|
| username | String | 用户名，唯一 |
| password | String | 密码，加密存储 |

### 作品（Creation）
| 字段 | 类型 | 说明 |
|------|------|------|
| imageUrl | String | 图片 URL |
| storyText | String | 故事文本 |
| creator | ObjectId → User | 作者 |
| likes | [ObjectId → User] | 点赞用户列表 |
| createdAt | Date | 创建时间 |

## API 接口

| 方法 | 路径 | 说明 | 认证 |
|------|------|------|------|
| POST | `/api/users/register` | 用户注册 | ❌ |
| POST | `/api/users/login` | 用户登录，返回 JWT | ❌ |
| POST | `/api/creations` | 上传新作品 | ✅ JWT |
| GET | `/api/creations` | 获取所有作品列表 | ❌ |
| POST | `/api/creations/:id/like` | 给作品点赞 | ✅ JWT |

## 本地运行

```bash
# 安装依赖
npm install

# 确保 MongoDB 已启动，配置 .env 文件
# 启动服务
npm start
```
