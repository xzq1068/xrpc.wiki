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
provider提供者上标注@XrpcService注解 ，服务启动时会将该接口进行暴露
```java
@XrpcService
@Service
public class UserProvider implements UserClient {

    @Override
    public String queryUser(String userId) {

        return "查询用户:" + userId;
    }

}
```

消费者应用配置

```yaml
xrpc:
  server:
    enable: false
    port: 20001
  register:
    nacos:
      namespace: 81d67530-c06d-451b-b295-51d1b121cf78
      serveraddr: 127.0.0.1:8848
```

消费者依赖注入提供者,使用@XrpcAutuwired标注 , 服务启动时会生成XrpcClient代理对象注入
```java
@RestController
public class TestController {


    @XrpcAutowired
    private TestClient testClient;

    @XrpcAutowired
    private UserClient userClient;

    @RequestMapping("/test")
    public String test() {
       return testClient.test();
    }

    @RequestMapping("/user")
    public String user(@RequestParam(required = false) String name) {
        return userClient.queryUser(name);
    }

}
```