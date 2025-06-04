Welcome to the xrpc wiki!

# xrpc-spring-boot-starter 使用说明
provider配置
```yaml
xrpc:
  server:
    enable: true
    port: 20001
  register:
    nacos:
      namespace: xxx
      serveraddr: 127.0.0.1:8848
```