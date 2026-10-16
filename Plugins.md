# 插件系统

> 本篇对应**已发布版本 V1.4.2.5**。插件系统从该版本起正式可用。

服务端可以加载 **JavaScript 插件**。插件由 `qjsc` 编译成**字节码**后交给服务端，服务端只执行字节码 —— 没有源码求值入口，也不能读文件、联网或起进程。

## 为什么是字节码

- 服务器通常跑在别人的机器上，插件不能是一个"能执行任意代码的开关"；
- 只接受字节码，服务端就不需要携带 JS 解析器入口，也就没有 `eval` 这类逃逸面；
- 插件由作者在本地编译好再分发，出错时也容易复现。

## 开关与运行

| 阶段 | 做法 |
| --- | --- |
| 编译期 | 构建时定义 `SFS_PLUGINS=1`（不定义时 quickjs 源码完全不参与构建） |
| 运行期 | 环境变量 `SFS_PLUGINS=0` 可临时关闭；`SFS_PLUGIN_PATH` 指定插件字节码（默认 `plugins/test_broadcast.qbc`） |

```sh
# 1) 编译插件（必须加 -b：不加的话 qjsc 产出的是 C 源码而不是字节码）
qjsc -b -o my_plugin.qbc my_plugin.js

# 2) 起服务端并加载它
SFS_PLUGINS=1 SFS_PLUGIN_PATH=my_plugin.qbc ./sfs-server-kcp-arm --port 9806
```

**关闭插件时的零开销**：不定义 `SFS_PLUGINS` 时，quickjs 的源码不参与构建，产物与引入插件系统之前**逐字节一致**。

## 插件能调用的 API

插件通过全局对象 `sfs` 调用。**能力位**按类别划分，插件必须显式声明要用的能力，没有声明的调用一律被拒绝。

| 类别 | 能力位 | API |
| --- | --- | --- |
| 日志 | 写日志 | `sfs.log(text)` |
| 消息 | 发消息 | `sfs.sendMessage(playerId, text)`（`playerId < 0` 表示全体广播）、`sfs.broadcast(text)` |
| 查询 | 不需要 | `sfs.players()`、`sfs.getWorldTime()`、`sfs.serverInfo()` |
| 管理 | 管理类 | `sfs.kick(id, reason)`、`sfs.clearDebris(maxParts)`、`sfs.setTimeScale(x)` |
| 火箭 | 读 / 写火箭 | `sfs.readRocket(id)`、`sfs.writeRocket(view)`（**接口已就绪，服务端侧尚未开放**）|

返回值约定：`0` 表示成功；负数表示被拒绝（无能力、参数非法、目标不存在、预算用尽等）。

## 插件能收到的事件

事件以**每秒一批**的方式投递，不是按帧回调。单个事件不携带全部信息 —— 例如在线玩家名单只在世界快照里，控制台命令事件里没有。

| 事件 | 时机 | 关键字段 |
| --- | --- | --- |
| `worldSnapshot` | 每秒一次 | `tick`、`worldTime`、`rockets[]`、`players[]`、`droppedRockets` |
| `playerJoined` / `playerLeft` | 玩家进出 | `player.playerId`、`player.name` |
| `chatMessage` | 玩家聊天 | `text`、`player.playerId` |
| `command` | 服务端控制台命令 | `command`（命令名）、`text` |

## 示例插件

仓库里 `Plugin/` 目录按类别给出五个示例，每个文件都能独立编译运行，**注释即文档**：

| 文件 | 类别 | 编译后可用命令 |
| --- | --- | --- |
| `example_01_log.js` | 日志 | 无需命令（每 30 秒自动输出一行）|
| `example_02_message.js` | 消息 | `hi`（全体广播）、`dm`（私聊）|
| `example_03_query.js` | 查询 | `qstatus`（**别用 `status`**，那是服务端内置命令）|
| `example_04_admin.js` | 管理 | `clean`、`speed2`、`boot` |
| `example_05_rocket.js` | 火箭 | 无需命令（演示接口形状）|

综合示例见 `Server/cpp/plugins/test_broadcast.js`（提供 `test` / `who` 两个命令）。

## 安全边界

- **没有**文件读写、网络访问、进程与线程、`eval`、高精度计时；
- 每个插件一份独立运行时，只在服务端主循环线程上执行；
- 每插件独立的内存上限、栈上限、每轮指令预算与 API 调用预算；
- 超预算或抛异常会被标记为故障并**停止向该插件投递事件**，不影响其他插件与服务端；
- 写回火箭需要限流与数值校验（拒绝 `NaN` / `Infinity` 一类的非法值）。

## 写插件时容易踩的两个坑

1. **`qjsc` 必须加 `-b`**：不加时产出的是 C 源码，服务端会拒绝加载；
2. **`-b` 的字节码按模块作用域编译**，函数声明不会自动成为全局 —— 插件末尾必须写 `globalThis.onEvent = onEvent;`，否则服务端找不到入口。

> 另外：插件新增的**控制台命令名不能与服务端内置命令重名**（`help` / `status` / `say` / `kick` / `stop` / `players` 等），重名时内置命令优先。
