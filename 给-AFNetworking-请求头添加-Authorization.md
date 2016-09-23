有时候调用后天接口需要 Authorization 认证，没有在请求头里面添加 Authorization 认证的话服务器会返回401 Unauthorized 错误。AFNetworking 3.0 正好有这样的方法供我们使用只需要一句代码即可：
```
[manager.requestSerializer setAuthorizationHeaderFieldWithUsername:@"admin" password:@"public"];
```
