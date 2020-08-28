Welcome to the config wiki!
1 启动eureka,config两个服务

2 浏览器输入
http://localhost:8090/mi-foo/test
返回：
`{"name":"mi-foo","profiles":["test"],"label":"master","version":"1d227fb13b81a7994603d8e247eb04d07522bf77","state":null,"propertySources":[{"name":"https://github.com/nhchun/config.git/mi-foo-test.properties","source":{"profile":"test-1.0"}},{"name":"https://github.com/nhchun/config.git/mi-foo.properties","source":{"profile":"default-1.0"}}]}`