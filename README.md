# 大学新生智慧迎新平台

一个基于Vue3的大学新生迎新管理系统，支持新生、迎新工作人员和学校管理员三种用户角色。

## 功能特性

### 新生端功能
- 📝 在线报到注册
- 💳 学费缴纳管理
- 🏠 宿舍信息查询
- 👤 个人信息管理
- 📱 移动端适配

### 工作人员端功能
- 👥 新生信息管理
- 🏠 宿舍分配管理
- 💰 缴费审核管理
- 📊 数据统计分析

### 管理员端功能
- 🔐 用户权限管理
- ⚙️ 系统配置管理
- 📈 数据统计分析
- 📋 系统日志查看

## 技术栈

- **前端框架**: Vue 3
- **构建工具**: Vite
- **UI组件库**: Element Plus
- **状态管理**: Pinia
- **路由管理**: Vue Router
- **HTTP客户端**: Axios
- **日期处理**: Day.js

## 项目结构

```
src/
├── components/          # 公共组件
├── layout/             # 布局组件
├── router/             # 路由配置
├── stores/             # 状态管理
├── styles/             # 全局样式
├── views/              # 页面组件
│   ├── student/        # 新生端页面
│   ├── staff/          # 工作人员端页面
│   └── admin/          # 管理员端页面
└── main.js             # 入口文件
```

## 快速开始（前后端）

### 环境要求
- Node.js >= 16.0.0
- npm >= 7.0.0

### 1) 安装依赖
前端（项目根目录）：
```bash
npm install
```
后端（backend-nodejs）：
```bash
cd backend-nodejs
npm install
```

### 2) 准备数据库（MySQL）
创建数据库：
```sql
CREATE DATABASE IF NOT EXISTS yingxin_management CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```
在 `backend-nodejs/.env` 配置连接信息（示例）：
```
PORT=8080
JWT_SECRET=please-change-me
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=你的密码
DB_NAME=yingxin_management
```
首次启动后端会自动创建/修复 `users` 表结构，并初始化三个测试账号（student/staff/admin，密码均为 123456）。

### 3) 启动后端
```bash
cd backend-nodejs
npm run dev
```
启动地址：`http://localhost:8080`

### 4) 启动前端
```bash
cd ..
npm run dev
```
开发环境通过 Vite 代理将 `/api` 转发到后端（见 `vite.config.mjs`）。

### 构建生产版本
```bash
npm run build
```

### 预览生产版本
```bash
npm run preview
```

## 账号与登录

### 新生账号
- 用户名: `student`
- 密码: `123456`

### 工作人员账号
- 用户名: `staff`
- 密码: `123456`

### 管理员账号
- 用户名: `admin`
- 密码: `123456`

### 新生注册与登录（当前实现）
- 注册入口：登录页“注册新生”。
- 注册字段：姓名、密码、专业。
- 注册成功：自动登录并跳转到 Dashboard，数据库 `users` 表将写入一条角色为 `student` 的记录。
- 登录方式：支持使用“姓名 或 用户名”进行登录（后端会用 `username=? OR name=?` 匹配）。注册时系统会将用户名优先设置为“姓名”，若重名将自动追加随机数字确保唯一；返回值中包含生成的 `username`，前端会自动存到 `localStorage.lastUsername` 用于下次默认回填。

## 功能说明

### 新生端
1. **报到注册**: 填写个人信息，上传相关证件
2. **缴费管理**: 查看缴费状态，在线缴纳学费
3. **宿舍查询**: 查看宿舍分配情况，了解室友信息
4. **个人中心**: 管理个人信息，修改密码等

### 工作人员端
1. **新生管理**: 查看新生列表，审核报到材料
2. **宿舍分配**: 为新生分配宿舍，管理宿舍信息
3. **缴费审核**: 审核新生缴费情况
4. **数据统计**: 查看各类统计数据

### 管理员端
1. **用户管理**: 管理系统用户，分配权限
2. **系统配置**: 配置系统参数，管理基础数据
3. **数据统计**: 查看系统整体数据统计
4. **系统监控**: 监控系统状态，查看日志

## 开发说明

### 代码规范
- 使用 ESLint 进行代码检查
- 遵循 Vue 3 Composition API 规范
- 组件命名采用 PascalCase
- 文件命名采用 kebab-case

### 提交规范
- feat: 新功能
- fix: 修复问题
- docs: 文档更新
- style: 代码格式调整
- refactor: 代码重构
- test: 测试相关
- chore: 构建过程或辅助工具的变动

## 浏览器支持

- Chrome >= 87
- Firefox >= 78
- Safari >= 14
- Edge >= 88

## 后端与数据库说明

### 主要表：users
字段：
- id
- username（唯一，用于后续登录；注册时默认为姓名，重名自动加后缀）
- password_hash（加密后的密码）
- name（姓名）
- role（student/staff/admin）
- major（学生专业，可空）
- department（工作人员/管理员部门，可空）
- created_at（可空，自动）

### 主要接口（/api/v1）
- POST `/auth/register`：{ name, major, password } → { accessToken, user }
- POST `/auth/login`：{ username(可填姓名), password, role? } → { accessToken, user }
- GET `/users/me`、PATCH `/users/me`、PUT `/users/me/password`
- 管理端：GET/POST/PATCH/DELETE `/admin/users`

## 常见问题
- 401 登录失败：检查角色选择是否正确、姓名/用户名与密码是否匹配。
- 500/字段不存在：后端会在启动时自动补齐 `users` 表缺失列；若仍报错，重启后端并贴出控制台错误给开发者排查。
- 端口占用（8080）：先结束旧的 node 进程，或临时修改 `.env` 中 `PORT`。

