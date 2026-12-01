# Config

new-api 配置包含两部分: 部署配置和应用配置.

## 部署配置

部署配置通过 `docker-compose.yml` 文件进行配置, 主要包括服务端口、数据库连接、Redis 连接等.

必须修改的配置参数包括:
- `SQL_DSN`: 与 `POSTGRES_PASSWORD` 中的密码保持一致, 用于连接 PostgreSQL 数据库.
- `REDIS_CONN_STRING`: 用于连接 Redis 服务器.
- `SESSION_SECRET`: 用于加密 session 的密钥, 可使用 `openssl rand -base64 32` 生成随机字符串.
- redis 服务中 `command` 配置项中的 `requirepass` 参数, 用于设置 Redis 访问密码, 与 `REDIS_CONN_STRING` 中的密码保持一致.
- `POSTGRES_PASSWORD`: PostgreSQL 数据库的密码.

可调整的配置参数包括:
- `CRITICAL_RATE_LIMIT`
- `STREAMING_TIMEOUT`

[import](./docker-compose.yml)

## 应用配置
