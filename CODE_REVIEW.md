# mrpc 代码评审报告

- 评审对象：`github.com/dayueba/mrpc`（`master` @ `d594e3e`）
- 代码规模：63 个 Go 文件，约 3.4k 行；26 次提交（2022-10-12 ~ 2023-04-21）
- 评审日期：2026-12-24
- 评审方式：静态通读核心代码（server / service / client / transport / codec / protocol / connpool / selector / interceptor / ratelimit / breaker / plugin / log / examples）
- 未验证项：本机没有 Go 工具链，`go build ./...`、`go vet ./...`、`go test -race ./...` 均未执行，examples、consul、jaeger 未实际启动；涉及编译和运行期行为的结论需在 Go 环境下复核
- 背景说明：个人学习项目，本报告仅作阶段复盘存档，不计划继续维护

## 一、总体结论

**作为学习项目：广度完整、结构清楚、值得肯定；作为可承载真实流量的 RPC 框架：核心路径存在多处正确性与稳定性缺陷，目前不具备投产条件。**

项目按“完整 RPC 框架”的思路铺开了协议、编解码、传输、连接池、负载均衡、服务发现、拦截器、限流、熔断、链路追踪、日志和插件体系，并配套了设计文档与独立压测仓库，能看出是按工程流程在练习造轮子。主要短板在深度：错误传播、并发配置、超时控制、连接池、退出流程这几条主链路都有硬伤，而测试几乎为空，导致这些问题没有被发现。

## 二、做得好的地方

1. **分层与边界清晰**：transport / codec / selector / connpool / interceptor / plugin 各自独立，函数式 Option 风格统一，注册表模式为 codec、selector、transport、plugin 留了扩展位。
2. **服务注册较严谨**：`server.go:60-174` 通过反射注册服务，并用 `checkMethod` 校验方法签名（context、指针入参/出参、error 返回值），非法方法会在注册时报错。
3. **拦截器链**：`interceptor/Interceptor.go` 用闭包组合实现客户端/服务端双侧拦截器，签名与 kratos / go-zero 一致，易于理解。
4. **连接池具备基本完整性意识**：singleflight 建池、空闲检查、`isConnAlive` 死连接探测、4MB 包长上限、连接级 panic recover。
5. **组件覆盖广**：consul 注册发现、jaeger 追踪、zap 日志、BBR 与最大并发限流、SRE 熔断，以及多组可运行示例。
6. **文档与自我认知**：设计文档覆盖网络 IO、消息协议、连接池、限流、熔断、负载均衡、重试、错误码等主题；README 对“不够优雅”的说明和 todo 列表是诚实的。

## 三、问题清单

### P0：核心路径缺陷

#### 1. 服务端拦截器路径吞掉业务 error

- 位置：`server.go:119-124`（对比无拦截器分支 `server.go:97-116`）
- 现象：`getServiceMethods` 生成的 `methodHandler` 在 `len(ceps) > 0` 时，内部 `handler` 固定返回 `values[0].Interface(), nil`，方法返回的 error 被丢弃；只有无拦截器时才把 error 转成 `protocol.RpcError`。
- 影响：任何业务失败在有拦截器时都会以 `[msgId, "reply", nil]` 返回，客户端当作成功。`InitPlugins` 会把 Jaeger interceptor 追加进 `s.opts.interceptors`（`server.go:252`），因此**启用任意拦截器或插件即触发**；熔断器永远 `MarkSuccess`，限流也拿不到真实错误。
- 建议：拦截器路径复用无拦截器分支的错误转换逻辑，并补一条“注册拦截器 + 方法返回 error”的端到端测试。

#### 2. 客户端共享可变状态，拦截器链随调用增长

- 位置：`client/client.go:67-70`、`client/client.go:111-118`、`client/options.go:47-51`、`client/client.go:150-152`、`transport/client_transport.go:39-54`
- 现象：
  - `Invoke` 每次把调用级 Option 应用到全局 `c.opts`，超时、拦截器等配置跨调用残留且不并发安全；
  - `WithInterceptor` 是 `append`，每次 `Call(..., opts...)` 都会向 `c.opts.interceptors` 再追加一遍，`examples/jaeger` 的 500 次循环会叠加出 500 层拦截器；
  - `NewClientTransport()` 返回全局单例 `transport.DefaultClientTransport`，`Send` 直接改写该单例的 `c.opts`，多个 client / 多个目标并发调用会互相覆盖 serviceName、target、selector、pool、timeout。
- 影响：并发调用下配置错乱、请求可能发往错误目标、拦截器重复执行且内存持续增长，`-race` 必报。
- 建议：每次调用构造独立的 options 副本；client transport 改为无状态或每次调用新建；拦截器链在构建 client 时固定，不在调用时追加。

#### 3. 超时没有落到 socket 上

- 位置：`transport/client_transport.go:56-105`、`service.go:83`、`transport/server_transport.go:213-219`
- 现象：`WithTimeout` 只包装了 ctx，`SendTcpReq` 仅在写循环间隙检查 ctx，读写均未设置 `SetDeadline`；服务端 `WithServerTimeout` 传给了 transport，但 `server_transport.go` 从未读取 `opts.Timeout`，也没有给连接设置读写 deadline；`write` 吞掉写错误并总是返回 nil。
- 影响：对端卡死、网络半开时客户端永久阻塞（`WithTimeout` 无效）；服务端慢连接会长期占住 goroutine 和连接；写失败后连接状态不可知。
- 建议：根据 ctx Deadline 为连接设置 `SetDeadline`（至少客户端读）；服务端实现读写超时；写失败向上返回并关闭连接。

#### 4. 连接池计数、idle 判定与并发访问有误

- 位置：`pool/connpool/channel_pool.go:47,68,95,133`、`pool/connpool/channel_pool.go:39`、`pool/connpool/conn.go:53`
- 现象：
  - `inflight` 仅在建连时 `+1`（`channel_pool.go:68`），从未 `-1`；`:47` 还是非原子读；
  - 默认 `maxCap=1000000`，`Get` 的逻辑是“有 idle 就取，没有就拨号”，并发上来直接无上限建连；累计建连数超过 `maxCap` 后又永不拨号，只能等待空闲连接，连接丢失后无法恢复；
  - 空闲时间戳 `t` 只在 `wrapConn` 设置（`:95`），`Put` 不刷新，`:133` 实际按“连接创建时间”判断 idle，活跃复用的连接超过 `idleTimeout` 也会被回收；
  - `unusable` 在 `channel_pool.go:39`、`conn.go:53` 等处无锁读，与 `MarkUnusable` 存在数据竞争；
  - 池没有 `Close`，`RegisterChecker` 启动的 goroutine 永不退出，地址对应的池无法释放。
- 影响：突发流量下连接数失控；达到 `maxCap` 或连接丢失后请求只能等到 ctx 超时；活跃连接周期性被误回收；`-race` 报错；长期运行泄漏 goroutine 与内存。
- 建议：用原子量或条件变量正确统计 in-use 连接；明确“池满时阻塞等待空闲连接”的语义；`Put` 刷新空闲时间；`unusable` 改为锁或 atomic 保护；增加 `Close` 并让 checker 可退出。

#### 5. 优雅退出整条链路走不通

- 位置：`server.go:202-215`、`service.go:93`、`server.go:218`、`transport/server_transport.go:61-65`
- 现象：`Server.Serve` 先调用阻塞的 `s.service.Serve`（`service.go:93` 阻塞在 `<-s.ctx.Done()`），后面的 `signal.Notify` 和 `s.Close()` 是死代码；而 ctx 只有 `Close` 才 cancel，`Close` 只有收到信号后才调用，形成死循环。`s.closing = false`（`server.go:218`）是笔误。即使 ctx 被取消，serve goroutine 收到 `ctx.Err()` 也会 `log.Fatalf` 直接 `os.Exit(1)`，且 listener 没有 Close。
- 影响：无法优雅关闭、无法释放端口、在途请求无法排空，进程只能被强杀。
- 建议：`Serve` 中让 `ListenAndServe` 与信号 select 并行；`Close` 依次 cancel ctx → 关闭 listener → 等待在途请求；transport 中不要 `os.Exit`，把错误返回给调用方。

#### 6. 错误响应与错误码不成立

- 位置：`service.go:141-144`、`transport/server_transport.go:198-208`、`client/client.go:136-144`、`protocol/msg.go:10-14`
- 现象：
  - 未知方法、请求解包失败等框架错误，`Handle` 返回 error 后，transport 仍用 `Encode(nil)` 写出 0 长度帧，客户端得到的是 `unmarshal nil or empty bytes` 而非 RPC 错误；
  - 业务错误结构 `RpcError` 用 msgpack tag `error_code` 编码，客户端用默认 mapstructure 匹配字段名 `ErrorCode`，大概率读不到错误码（message 可以）；
  - `protocol.RpcError` 与 `codes.Error` 两套错误模型并存，均未打通。
- 影响：调用方无法区分框架错误、网络问题和业务错误，也无法按错误码处理。
- 建议：框架层错误也编码为标准错误响应；统一错误模型与字段映射，并用测试锁定错误码往返。

#### 7. msgId 从不自增

- 位置：`client/client.go:47-56`
- 现象：`msgId := c.msgId`，只在 `== math.MaxInt32` 时重置为 1，但从未 `c.msgId++`，实际恒为 `"0"`；且 `c.msgId` 无并发保护。服务端回包携带的 msgId 客户端也从不校验。
- 影响：当前“一请求一连接”模型掩盖了问题；一旦引入连接复用、批量或异步调用就会串包、无法匹配响应。
- 建议：使用 atomic 或加锁自增；回包时校验 msgId。

### P1：功能与组件问题

#### 8. Consul 插件只够 demo

- 位置：`plugin/consul/consul.go:49-56,74,135-143`、`server.go:219`
- 现象：注册的 key 尾部就是 `opts.SvrAddr` 原值（示例里是 `:8000`），解析出来的地址也是 `:8000`，同机碰巧可连、跨机必失败；`balancerName` 字段从未赋值，永远走默认 random；没有 TTL / 健康检查 / 注销，节点下线后永久留在 KV；`ConsulSvr` 全局单例被 `Init` 改写。
- 建议：注册可路由的 `host:port`（用 `utils.Extract` 解析实际地址）；开启 TTL / 健康检查并在 `Close` 时注销；暴露 balancer 配置；避免全局单例状态。

#### 9. Jaeger 实际上不传播链路

- 位置：`plugin/jaeger/jaeger.go:67-75,85-87`
- 现象：客户端把 span context inject 到临时 `mdCarrier` 后直接丢弃，没有随请求或 metadata 发出；服务端从空 carrier extract，永远没有 parent span。客户端也没接入插件体系（只有 `NewServer` 遍历 `PluginMap`），需要手动挂拦截器。
- 影响：只能看到互不相连的本地 span，分布式追踪名存实亡。
- 建议：把 carrier 编码进请求元数据并随协议传递（协议需要先支持 header / metadata），或者删除传导代码、只保留本地 span 并如实说明。

#### 10. 随机负载均衡同一秒内总选同一节点

- 位置：`selector/random_balancer.go:12-19`
- 现象：每次 `Balance` 都执行 `rand.Seed(time.Now().Unix())`，同一秒内 seed 相同，`Intn` 结果相同。
- 建议：只初始化一次随机源（Go 1.20+ 自动 seed），或使用局部 `rand.New` / 每 goroutine 随机源。

#### 11. 并发限流与熔断器的细节问题

- 位置：`interceptor/ratelimit/maxconcurrency/maxconcurrency.go:23-30`、`breaker/breaker.go:32-48`
- 现象：`maxconcurrency` 在锁内非原子读 `inFlight`，done 回调却用 atomic 减，存在数据竞争；`breaker.Client` 未传 `WithBreaker` 时会 nil 解引用；本地拒绝也会 `MarkFailed`，业务错误同样计入熔断（目前被问题 1 掩盖）。
- 建议：`inFlight` 读写统一用原子操作或统一在锁内；构造时检查 breaker 非空；只对可恢复的调用失败计入熔断。

### P2：设计与工程卫生

- **协议偏脆**：请求采用位置数组 `[msgId, type, path..., params]`（`client/client.go:90-96`、`service.go:112-122`），没有版本、flags、状态码、header、压缩；`protocol.Request` 仅在客户端组装一次又被断言回来，`protocol.Response` 是空结构体。设计文档中的协议成果没有完全落到实现上。
- **扩展点空置**：`GetSerialization`、`GetCodec`、`GetServerTransport`、`GetClientTransport` 在热路径上都没有被使用；默认帧被命名成 `"proto"` 有误导性；`ServerOptions` 里的 `maxConcurrency`、`closing`、`serviceName`、`network` 以及 transport 的 `Timeout` 都是死字段或死选项。
- **调试输出与旧代码残留**：库代码里有 `fmt.Println("ping")`、`conn count`、每次拨号的连接计数（`transport/server_transport.go:86,98`、`pool/connpool/pool.go:113`、`service.go:101`）；大量注释掉的 radix tree 旧实现；拼写错误如 `examples/intercepror/`、`selector/banlancer.go`、`codes.BusinuessError`。
- **检查工具被关掉**：`.pre-commit-config.yaml` 中 `go-vet`、`go-unit-tests`、`go-build`、`golangci-lint` 全部注释掉，只剩格式化类钩子。
- **测试约等于零**：`server_test.go` 只有 2 行，`client/client_test.go` 的 `TestClient` 为空函数，`pool/connpool/pool_test.go` 依赖本机 8000 端口、在 goroutine 里调用 `t.Fatal`，`BenchmarkPool_Get` 在循环里 `defer conn.Close()` 导致连接一直累积到函数结束。协议往返、错误路径、拦截器、连接池并发均无覆盖。
- **与 kratos / go-zero 的关系**：拦截器签名、`log` 包、BBR、SRE 熔断、breaker 语义均明显源自 kratos / go-zero（BBR 直接依赖 aegis 的 window / cpu）。作为学习项目这很正常，但若要公开或对外展示，建议在 README 注明来源与许可证；自研部分（连接池、transport、consul 插件）恰好也是 bug 最集中的部分。
- **依赖**：Go 1.18；引入 consul api、jaeger-client、zap、aegis、msgpack 等，依赖面合理，但需留意其维护状态。

## 四、如日后重新拾起，建议的优先顺序

1. 修 P0-1（错误传播）与 P0-6（错误响应与错误码），补“带拦截器的 error 路径”端到端测试。
2. 去掉共享可变状态：`Invoke` 使用局部 options；client transport 无状态化；拦截器链在构建期固定；msgId 原子自增。
3. 把超时与取消真正落到 socket：统一的连接 deadline 管理。
4. 重写连接池计数与等待语义，增加 `Close`，消除数据竞争。
5. 重构 `Serve` / `Close` 生命周期。
6. 修随机均衡、Consul 地址与注销、Jaeger 传播。
7. 补测试并把 `go vet` / `go test -race` / `go build` 接回 pre-commit 或 CI。

> 本项目定位为学习作品，不计划继续维护；以上排序仅作为复盘记录，供以后回看或有需要时参考。

## 五、验证建议

在装有 Go 工具链的环境下执行：

```bash
go build ./...
go vet ./...
go test -race ./...
```

再分别启动 `examples/helloworld/server` 与 `examples/helloworld/client` 做一次端到端冒烟；consul、jaeger、breaker、ratelimit 示例依赖对应中间件或服务端，需按需单独验证。

---

**评审局限**：本报告基于静态阅读，未编译、未运行、未做竞态检测；第 6 条中 mapstructure 字段匹配以及各示例在运行期的实际表现，均应以实际运行结果为准。
