1. 安装 [**`sqlx`**](https://github.com/launchbadge/sqlx/blob/main/sqlx-cli/README.md#install)：
```bash
cargo install sqlx-cli
```

2. 设置环境变量
```bash
source ../.env
```

3. 创建数据库
```bash
sqlx database create
```

4. 创建数据表
```bash
sqlite3 url_shortener.db < migrations/schema.sql
```

5. 查看表
```bash
sqlite3 url_shortener.db ".tables;
```

6. 测试运行
```bash
cargo run
```

7. 构建
```bash
cargo build --release
```
