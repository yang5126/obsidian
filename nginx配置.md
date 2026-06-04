# Nginx 前端服务配置

## 配置文件位置
`C:\nginx\nginx-1.31.1\conf\nginx.conf`

## 端口分配

| 服务 | 目录 | 端口 | 反向代理 |
|------|------|------|----------|
| gdt_lg | C:/webdist/gdt_lg/dist | 8081 | `/scm_server/` → `localhost:8097` |
| gdt_ly | C:/webdist/gdt_ly/dist | 8082 | `/scm_server/` → `localhost:18098` |
| gdt_mt | C:/webdist/gdt_mt/dist | 8083 | `/scm_server/` → `localhost:8070` |
| big | C:/webdist/big | 8084 | - |
| gdt_h5 | C:/webdist/gdt_h5 | 8085 | - |

## 常用命令

```bash
# 测试配置语法
C:\nginx\nginx-1.31.1\nginx.exe -t -p C:\nginx\nginx-1.31.1

# 重新加载配置
C:\nginx\nginx-1.31.1\nginx.exe -s reload -p C:\nginx\nginx-1.31.1

# 启动
C:\nginx\nginx-1.31.1\nginx.exe -p C:\nginx\nginx-1.31.1

# 停止
C:\nginx\nginx-1.31.1\nginx.exe -s stop -p C:\nginx\nginx-1.31.1
```

## 说明
- 所有服务均配置了 SPA 路由支持（`try_files $uri $uri/ /index.html`）
- 修改 nginx.conf 后请执行 `nginx -t` 验证，然后 `nginx -s reload` 生效
- 每次修改后请同步更新此文档
