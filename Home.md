
## 开发

```bash
# 格式化
cargo fmt

# 检测
cargo fmt -- --check
```

## 构建

1. 创建数据表
```bash
sqlite3 url_shortener.db < migrations/schema.sql
```

2. 查看表
```bash
sqlite3 url_shortener.db ".tables";
sqlite3 url_shortener.db ".schema urls";
```

3. 测试运行
```bash
cargo run
```

4. 构建
```bash
cargo build --release
```

## 使用
> 查看服务
```bash
$ curl http://127.0.0.1:3000/

Short URL Service
```

> 创建短链
```bash
# 随机生成
$ curl -X POST http://127.0.0.1:3000/shorten -d '{"url": "https://github.com/forkdo/shorturl"}' -H "Content-Type: application/json"

{"short_code":"6ef212fa","short_url":"http://localhost:3000/6ef212fa"}
```
```bash
# 自定义短码
$ curl -X POST http://127.0.0.1:3000/shorten -d '{"url": "https://github.com/forkdo/shorturl", "code": "shorturl"}' -H "Content-Type: application/json"

{"short_code":"shorturl","short_url":"http://localhost:3000/shorturl"}
```

> 查看短链
```bash
$ curl -I http://localhost:3000/6ef212fa

HTTP/1.1 307 Temporary Redirect
location: https://github.com/forkdo/shorturl
content-length: 0
date: Tue, 04 Mar 2025 10:55:09 GMT
```

> 获取短链
```bash
$ curl http://localhost:3000/get/6ef212fa

{"short_code":"6ef212fa","original_url":"https://github.com/forkdo/shorturl"}
```

> 查询数据库中的数据
```sql
$ sqlite3 url_shortener.db 'select * from urls'

1|a6b070e5|https://github.com/forkdo/shorturl
2|bb81d89c|https://github.com/jetsung
3|f96eaa5a|https://gitcode.com/jetsung
```