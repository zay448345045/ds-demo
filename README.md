---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 86485237ec2b137506b3cf57f77ae49b_fd96d74af84c11f1aa13525400ffa3eb
    ReservedCode1: OtMtPkgKbvJ01bIT9PpOIpoI3D2eSFm8O5Ih+FDuYTJqV3T2V6+6gcGCYcA0lA7q5FYekc9yX0MAZNz1jAI8UYS88UrjKNgxU16RVX+LjlKSDQ2d5hykD5jNXHs8SRW4AUHT0sgJbCNdtx9WqNJ8uIwYwkL5ONMSv3FQKbgUy1Q9QOo9T/iER/Bmytw=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 86485237ec2b137506b3cf57f77ae49b_fd96d74af84c11f1aa13525400ffa3eb
    ReservedCode2: OtMtPkgKbvJ01bIT9PpOIpoI3D2eSFm8O5Ih+FDuYTJqV3T2V6+6gcGCYcA0lA7q5FYekc9yX0MAZNz1jAI8UYS88UrjKNgxU16RVX+LjlKSDQ2d5hykD5jNXHs8SRW4AUHT0sgJbCNdtx9WqNJ8uIwYwkL5ONMSv3FQKbgUy1Q9QOo9T/iER/Bmytw=
---

# Hollow Wake — 页内权威服务端版本（WASM）

纯静态站点，不需要任何远端服务器：Hollow Wake 的 C# 权威服务端被编译为 .NET WebAssembly，在玩家浏览器标签页内运行，客户端通过一层“本地 WebSocket”桥接直连同一页面内的服务端。已从连接界面一路验证到进入世界（zone 0_0 / Ninewells）。

## 目录结构

```
hollow-wake-inpage/
├─ index.html                     # 入口：启动 WASM 引擎 + 加载客户端 + 桥接 WebSocket
├─ assets/index-tRLONO0W.js       # 官方 web 客户端构建产物
├─ assets/style-HnI3Wv43.css
├─ config.json / play-catalog.json / icon.svg / favicon.ico
├─ HollowWake.Wasm.runtimeconfig.json
└─ _framework/                    # .NET 8 browser-wasm 运行时与服务端程序集（186 个文件）
   ├─ dotnet.js, dotnet.native.wasm
   ├─ HollowWake.Wasm.wasm / HollowWake.Core.wasm / HollowWake.Protocol.wasm
   └─ *.wasm, supportFiles/（content/core 已预载进虚拟文件系统）
```

## 运行方式

产物必须经 HTTP 提供（`file://` 无法加载 wasm 与模块）：

```
cd hollow-wake-inpage
python3 -m http.server 8903
# 浏览器打开 http://127.0.0.1:8903/index.html
```

页面自动填入 `localhost:7778 / Player / dev` 并登录，进入 Mu 角色选择界面，选一个 calling、输入名字即可进入世界。

## 实现原理

1. **服务端不改写成 JS**：`HollowWake.Server` + `Core` + `Protocol`（约 6.9 万行）原样编译为 `net8.0 / browser-wasm`，只剔除 `TcpTransport`、`WebSocketTransport`、`WebRoot` 三个宿主相关文件。
2. **传输层替换**：新增 `BrowserTransport` 实现 `ITransport`，用内存队列代替 socket——`FromClient(bytes)` 注入客户端帧，`TakeOutbound()` 取服务端待发帧。
3. **导出层**：`[JSExport] Start / Send / Pump / Status / Log`。`Start()` 组装 `ServerConfig`（`ContentLayers=/content/core`、`DataDir=/tmp/hw/data`、`Auth=dev`、`TickRate=20`、`SnapshotRate=10`）并启动 `GameServer`；`Pump()` 每次驱动 `Step()` 一帧并把出站帧以 base64 返回。
4. **内容数据进虚拟文件系统**：`content/core`（约 1.4 MB / 120 文件）通过 `WasmFilesToIncludeInFileSystem` 以保留子目录的方式预载，服务端用普通 `File/Directory` API 即可读取。
5. **客户端零改造桥接**：入口页把 `window.WebSocket` 替换成 `LocalSocket`——`send()` 把二进制帧交给 `Engine.Send`，页面每帧轮询 `Engine.Pump()` 并把服务端出站帧分发给本地 socket 的 `onmessage`。客户端 `connection.ts` 完全不知情，仍按标准 WebSocket 语义工作。
6. **JSON 反射**：服务端协议层依赖 `System.Text.Json` 反射序列化，csproj 需开启 `<JsonSerializerIsReflectionEnabledByDefault>true</JsonSerializerIsReflectionEnabledByDefault>`，否则 WASM 裁剪后会抛 `Reflection-based serialization has been disabled`。

## 实测结果（Chromium headless，本地 http.server）

| 指标 | 结果 |
|---|---|
| 冷启动到登录界面 | 31.7 s（29 MB 未压缩产物、无 gzip、软件渲染） |
| 登录握手 | 0.3 s |
| 角色列表 | 6 个 calling（Holdfast / Kindler / Sower / Shade / Harrier / Binder） |
| 创建角色并进入世界 | 4.4 s |
| 进入后位置 | `Entered the world at 130, 111 (zone 0_0). Ninewells` |
| 服务端 tick | 稳定推进（`ticks` 持续增长，`open=True`） |
| 已下发特性 | `projectile_slabs_v1, entry_flow, cast_cues, cast_forecast_v1, entity_delta, interface` |
| 场景实体 | Hob / Hungering Hob / Grove Stag / Marcher / Spindlewatch Guard / Quartermaster 等按 zone 正常生成 |
| 控制台错误 | 仅一条无害 `404 /ws`（浏览器对静态服务器的 WebSocket 探测，桥接已接管实际连接） |

## 部署到 GitHub Pages 注意

- **不要删 `_framework` 下的 `.pdb` / `.symbols` / `.map`**：`dotnet.js` 的启动配置对这些文件有完整性与存在性校验，删除会导致 SRI 校验失败、运行时拒绝启动。
- GitHub Pages 对 `.wasm` 返回 `application/wasm`，可正常 `WebAssembly.instantiateStreaming`。
- 体积是主要成本：29 MB 未压缩，zip 约 10 MB；Pages 会 gzip，实际传输约 10–12 MB。首次进入等待约 10–30 s，视网络而定。
- 若沿用此前的加速站方案（gh.jsdelivr.fyi / github.fxxk.dedyn.io），wasm 属二进制资源，可直接用 `__ASSET_ROOT__` 绝对地址，但 `.wasm` 必须返回 `application/wasm`，代理返回 `text/plain` 时无法流式编译，只能回退 `arrayBuffer` 实例化。

## 已知限制

- 每个标签页是一个独立世界：服务端实例、内存存档（`/tmp/hw/data`）随页面生命周期存在，刷新即重开。
- 无跨玩家联机：没有共享权威进程，多人要同世界仍需真正的服务端。
- 单线程 WASM：客户端渲染与服务端 tick 共享主线程，低端设备可能掉帧；可后续迁移到 `browser-wasm` 多线程（需 COOP/COEP 头，Pages 不便支持）。
- 存档不落盘：`Auth=dev` 且 DataDir 在内存文件系统，角色数据不持久化。
- 与官方线上服务端行为差异仅在于传输层；游戏逻辑、内容加载、协议完全复用原实现。

## 复现构建

```
# 工具链：.NET SDK 8.0.404 + dotnet workload install wasm-tools
cd wasm-server
dotnet build -c Release
# 产物：bin/Release/net8.0/browser-wasm/AppBundle/
```

`HollowWake.Wasm.csproj` 关键项：`TargetFramework=net8.0`、`RuntimeIdentifier=browser-wasm`、`OutputType=Exe`、`Compile Include="hwserver/**/*.cs"`（服务端源码副本）、`Compile Include="src/*.cs"`（BrowserTransport + Engine + Program）、`WasmFilesToIncludeInFileSystem` 注入 `content/core`、复制 `wwwroot/**` 与客户端 `assets/` 到 AppBundle。
*（内容由AI生成，仅供参考）*
