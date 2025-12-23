# NestJS 开发启动模板

一个功能完善的 NestJS 项目启动模板，集成了常用功能模块，帮助快速开始 NestJS 项目开发。

## ✨ 功能特性

- 🚀 **开箱即用** - 预配置常用功能模块，快速启动项目
- 📦 **模块化设计** - 清晰的模块结构，易于扩展和维护
- 🗄️ **数据库支持** - 集成 TypeORM，支持 PostgreSQL，自动同步和迁移
- 🔴 **Redis 支持** - 集成 Redis，支持缓存和会话管理
- 📝 **日志系统** - 基于 Winston 的日志系统，支持文件轮转
- 🛡️ **异常处理** - 全局异常过滤器，统一错误响应格式
- 📊 **响应拦截** - 全局响应拦截器，统一 API 响应格式
- 🔧 **配置管理** - 基于 @nestjs/config 的环境配置管理
- 🌐 **API 版本控制** - 支持 URI 版本控制
- 🔒 **CORS 支持** - 可配置的跨域资源共享

## 🛠️ 技术栈

- **框架**: NestJS 11.x
- **语言**: TypeScript 5.7+
- **数据库**: PostgreSQL + TypeORM
- **缓存**: Redis (ioredis)
- **日志**: Winston + nest-winston
- **验证**: class-validator + class-transformer
- **工具**: dayjs, cross-env

## 📋 前置要求

- Node.js >= 18.x
- pnpm >= 8.x (推荐) 或 npm/yarn
- PostgreSQL >= 12.x
- Redis >= 6.x

## 🚀 快速开始

### 1. 克隆项目

```bash
git clone <repository-url>
cd yao-nest-start-template
```

### 2. 安装依赖

```bash
pnpm install
# 或
npm install
```

### 3. 配置环境变量

复制环境变量示例文件并配置：

```bash
cp env.example .env
```

编辑 `.env` 文件，配置以下内容：

```env
# 应用配置
APP_NAME=你的应用名
PORT=3000
CORS=true
PREFIX=/api
VERSION=1

# 数据库配置
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=your_username
DB_PASSWORD=your_password
DB_DATABASE=your_database
DB_SYNC=true
DB_MIGRATIONS_RUN=true

# Redis 配置
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your_redis_password

# 日志配置
LOG_ON=true
LOG_LEVEL=info
LOG_DIR=logs
```

### 4. 启动数据库和 Redis

确保 PostgreSQL 和 Redis 服务已启动。

### 5. 运行项目

```bash
# 开发模式
pnpm start:dev

# 生产模式
pnpm build
pnpm start:prod
```

应用启动后，访问 `http://localhost:3000/api/v1`

## 📁 项目结构

```
src/
├── app.module.ts              # 应用根模块
├── main.ts                    # 应用入口文件
├── common/                    # 公共模块
│   ├── config/               # 配置模块
│   ├── constants/            # 常量定义
│   ├── database/             # 数据库模块
│   ├── logger/               # 日志模块
│   └── redis/                # Redis 模块
├── filters/                   # 异常过滤器
│   └── bad-request.filter.ts # 全局异常过滤器
├── interceptors/              # 拦截器
│   └── response.interceptor.ts # 响应拦截器
├── interface/                 # 接口定义
│   └── response.interface.ts # 响应接口
├── modules/                   # 业务模块目录
└── utils/                     # 工具函数
    └── date.util.ts          # 日期工具
```

## ⚙️ 配置说明

### 应用配置

| 配置项     | 说明         | 默认值 |
| ---------- | ------------ | ------ |
| `APP_NAME` | 应用名称     | 应用名 |
| `PORT`     | 服务端口     | 3000   |
| `CORS`     | 是否启用跨域 | true   |
| `PREFIX`   | API 前缀     | /api   |
| `VERSION`  | API 版本     | 1      |

### 数据库配置

| 配置项              | 说明               | 默认值    |
| ------------------- | ------------------ | --------- |
| `DB_HOST`           | 数据库主机         | localhost |
| `DB_PORT`           | 数据库端口         | 5432      |
| `DB_USERNAME`       | 数据库用户名       | -         |
| `DB_PASSWORD`       | 数据库密码         | -         |
| `DB_DATABASE`       | 数据库名称         | -         |
| `DB_SYNC`           | 是否自动同步表结构 | true      |
| `DB_MIGRATIONS_RUN` | 是否自动运行迁移   | true      |
| `DB_POOL_SIZE`      | 连接池最大连接数   | 10        |
| `DB_POOL_MIN`       | 连接池最小连接数   | 2         |

### Redis 配置

| 配置项           | 说明       | 默认值    |
| ---------------- | ---------- | --------- |
| `REDIS_HOST`     | Redis 主机 | localhost |
| `REDIS_PORT`     | Redis 端口 | 6379      |
| `REDIS_PASSWORD` | Redis 密码 | -         |

### 日志配置

| 配置项      | 说明                                     | 默认值 |
| ----------- | ---------------------------------------- | ------ |
| `LOG_ON`    | 是否启用日志                             | true   |
| `LOG_LEVEL` | 日志级别 (error/warn/info/debug/verbose) | info   |
| `LOG_DIR`   | 日志目录                                 | logs   |

## 📝 使用示例

### 创建业务模块

```bash
# 使用 NestJS CLI 生成模块
nest g module modules/user
nest g controller modules/user
nest g service modules/user
```

### 使用数据库

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { User } from './entities/user.entity';

@Injectable()
export class UserService {
  constructor(
    @InjectRepository(User)
    private userRepository: Repository<User>,
  ) {}

  async findAll(): Promise<User[]> {
    return this.userRepository.find();
  }
}
```

### 使用 Redis

```typescript
import { Injectable } from '@nestjs/common';
import { RedisService } from '@/common/redis/redis.service';

@Injectable()
export class CacheService {
  constructor(private readonly redisService: RedisService) {}

  async set(key: string, value: string, ttl?: number): Promise<void> {
    await this.redisService.set(key, value, ttl);
  }

  async get(key: string): Promise<string | null> {
    return await this.redisService.get(key);
  }
}
```

### 使用日志

```typescript
import { Injectable } from '@nestjs/common';
import { LoggerService } from '@/common/logger/logger.service';

@Injectable()
export class UserService {
  constructor(private readonly loggerService: LoggerService) {}

  async createUser() {
    this.loggerService.log('创建用户', 'UserService');
    this.loggerService.error('错误信息', error.stack, 'UserService');
  }
}
```

### 统一响应格式

所有 API 响应会自动格式化为以下格式：

```json
{
  "code": 200,
  "message": "ok",
  "time": "2024-01-01 12:00:00",
  "data": {}
}
```

### 异常处理

抛出异常时，会自动格式化为统一格式：

```typescript
import { BadRequestException, NotFoundException } from '@nestjs/common';

// 抛出异常
throw new BadRequestException('用户不存在');
throw new NotFoundException('资源未找到');
```

响应格式：

```json
{
  "code": 400,
  "message": "用户不存在",
  "time": "2024-01-01 12:00:00",
  "data": null
}
```

## 📦 构建部署

```bash
# 构建项目
pnpm build

# 生产环境运行
pnpm start:prod
```

## 🔧 开发命令

```bash
# 启动开发服务器（监听模式）
pnpm start:dev

# 启动调试模式
pnpm start:debug

# 代码格式化
pnpm format

# 代码检查
pnpm lint
```
