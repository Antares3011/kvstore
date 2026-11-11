# 主从同步数据流与控制流程

本文对应当前主程序实现。`sync_transport` 选择全量传输方式（sendfile / rdma），`replication_mode` 选择增量方式（network / ebpf），两者可独立组合。所有流程图使用 Mermaid。

## 1. 通道与执行主体

```mermaid
flowchart LR
    C[普通客户端] -->|RESP 请求| M[主节点 server_reader 协程]
    M --> E[主节点内存引擎]
    E -->|fork 的一致性视图| P[快照子进程]
    P --> F[临时 RDB 文件]
    F --> T[主节点全量传输线程]
    T -->|sendfile：TCP 文件字节流| R[从节点全量接收线程]
    T -->|RDMA WRITE：独立 RDMA 数据通道| B[从节点完整注册内存]
    B --> R
    R -->|io_uring 写入；随后 fsync 和 CRC| D[从节点临时 RDB]
    D --> L[启动线程加载新引擎并替换]
    M -->|network：原始 RESP 入队| N[独立发送协程]
    M -->|ebpf：成功写入探针| K[内核 BPF ring buffer]
    K --> X[独立 kvs_forwarder 进程]
    N -->|原 TCP 连接| S[从节点 server_reader 协程]
    X -->|接管原 TCP 连接| S
    S --> SE[从节点内存引擎]
```

主从统一使用配置项 `port`。从节点连接 `master_host:port`，主节点普通客户端与同步连接复用同一个监听端口。RDMA 不额外监听 RDMA CM 端口，通过 TCP 交换连接参数和控制消息。

全量阶段使用后台线程收发；增量阶段从节点复用 `server_reader`，没有独立增量接收协程。network 的发送协程同时负责发送和读取执行回复。

## 2. 建连、快照边界与全量完成

```mermaid
sequenceDiagram
    participant S as 从节点启动/接收线程
    participant M as 主节点网络调度线程
    participant Q as 增量缓存会话
    participant P as 快照子进程
    participant T as 主节点传输线程
    S->>M: 建立 TCP；发送 8 字节 KVSYNC01
    M->>M: server_reader 将 fd 交给全量同步流程
    M-->>S: SYNC_MAGIC：身份确认
    S->>M: sync_request：传输方式、引擎、校验模式
    M->>M: 校验请求；拒绝并行全量同步或配置不匹配
    M->>Q: prepare：创建会话；ebpf 模式检查转发进程
    Note over M,Q: ebpf 不可用时拒绝本次同步，不要求主节点启动时已存在
    M->>Q: begin：开启缓存；ebpf 发开始标记
    M->>P: 立即 fork 获取快照
    Note over M,P: begin 到 fork 之间不让出协程，不插入客户端命令
    par 快照生成
        P->>P: 序列化到同目录临时文件
        P->>P: 等全部写完成；fsync；rename 到快照路径
        P-->>M: 子进程成功退出
    and 主节点继续服务
        M->>M: 执行客户端命令
        M->>Q: 缓存边界之后成功的写命令
    end
    M->>T: 重新打开快照文件；启动传输线程
    T->>T: 获取文件大小并计算 CRC32
    T->>S: sync_file：大小、CRC32、incremental=1
    Note over T,S: 执行 sendfile 或 RDMA 全量传输，见后续分图
    S-->>T: 文件写入结果：uint32，1 成功 / 0 失败
    S->>S: fsync 临时文件；校验整文件 CRC32
    S->>S: 加载新引擎，成功后替换旧引擎
    S->>T: SYNC_MAGIC：快照加载完成
    T-->>S: SYNC_MAGIC：主节点确认收到加载完成
    T-->>M: 传输线程结束
    M->>Q: ready：启动发送协程或交接 fd
    S->>S: 保存上游 fd；启动网络服务及 server_reader
    Q->>S: 顺序发送缓存命令，继续实时增量
```

一致性边界不是“收到同步请求”的时刻，而是 `kvs_repl_begin()` 紧接 `fork()` 的边界。当前依靠单线程命令执行且两者之间不让出协程，不使用写序号。fork 后父进程继续写，子进程通过写时复制保持边界时刻的数据视图。

加载完成 ACK 只表示快照已加载，不表示增量积压已追平。从节点启动服务与增量发送交接可并行推进，客户端可能在积压回放期间读到尚未追平的数据。

## 3. sendfile 全量数据与控制消息

```mermaid
sequenceDiagram
    participant M as 主节点传输线程
    participant S as 从节点接收线程
    participant F as 从节点临时文件
    Note over M,S: 已交换 sync_file 文件头
    S->>S: malloc 文件大小的完整内存；初始化 io_uring
    S-->>M: SYNC_RECEIVE_READY
    Note over M: 开始吞吐计时
    loop 直到实际发送字节数达到文件大小
        M->>S: sendfile，每次最多 1 MiB，按实际返回量推进
        S->>S: recv，每次最多 1 MiB，写入内存的下一偏移
    end
    S->>S: 累计接收字节数等于文件头大小
    S-->>M: SYNC_MEMORY_RECEIVED
    Note over M: 停止吞吐计时；仅打印文件大小与速度
    loop 每轮最多 8 个 1 MiB 写请求
        S->>F: io_uring 按文件偏移写入
        F-->>S: CQE；短写补齐，错误则失败
    end
    S-->>M: 文件写入结果 1 / 0
    Note over S,F: 成功后进入 fsync、CRC 和加载流程
```

数据与控制消息共用 TCP，按协议阶段和文件大小确定边界。接收完成 ACK 不表示落盘；文件写入结果也不包含后续 fsync。网络吞吐包含源文件读取、发送等待、接收到内存及接收 ACK 返回，不包含接收端准备和后续写文件、fsync、校验、加载。

## 4. RDMA 全量数据与控制消息

```mermaid
sequenceDiagram
    participant M as 主节点 RDMA 传输线程
    participant S as 从节点 RDMA 接收线程
    participant B as 从节点完整注册内存
    Note over M,S: 已交换 sync_file 文件头
    M->>M: 注册 8 MiB 发送缓冲区
    S->>S: 注册完整文件大小的接收内存；初始化 io_uring
    M->>S: TCP 发送 QPN、rkey、地址、LID、MTU、GID
    S->>M: TCP 发送自身 RDMA 描述符
    M->>M: QP 切换到 RTR / RTS
    S->>S: QP 切换到 RTR / RTS
    M->>S: TCP ready=1
    S->>M: TCP ready=1
    Note over M: 开始吞吐计时
    loop 每批最多 8 个 WR，每个最多 1 MiB
        M->>M: 从快照读入发送缓冲区
        M->>B: 单 QP RDMA WRITE 到文件对应偏移
        M->>M: 批量收割 CQE，确认整批写成功
        M->>S: TCP notice：本批字节数 n
        S-->>M: TCP ACK：回显 n
        Note over M,B: 发送缓冲区可复用；完整接收内存不覆盖旧批次
    end
    Note over M: 收到最后一批 ACK，停止吞吐计时
    S->>S: 全部接收后，io_uring 批量写临时文件
    S-->>M: TCP 文件写入结果 1 / 0
    Note over S: 成功后 fsync、CRC、加载并完成握手
```

每批 WR 以链表一次提交，每个 WR 都产生完成项，每次最多收割 8 个 CQE。CQ 先轮询 50 微秒，再等待完成事件，保留 30 秒超时。接收端没有逐 WR 的接收 CQE：通过发送端确认 RDMA WRITE 完成后发送的 TCP notice 推进协议。

## 5. network 增量转发

```mermaid
sequenceDiagram
    participant C as 客户端
    participant M as 主节点 server_reader / execute_request
    participant Q as 每从节点批量队列
    participant N as network_forward 发送协程
    participant S as 从节点 server_reader
    C->>M: SET / MOD / DEL
    M->>M: 执行引擎操作；必要时写 AOF
    alt 返回成功且存在有效缓存会话
        M->>M: 恢复原地解析修改的 RESP 分隔符
        M->>Q: 原始 RESP 直接复制进队列尾批次
        M->>M: 恢复解析后的分隔符
        M-->>C: 普通命令回复，不等待从节点执行
    else 非写命令或失败命令
        M-->>C: 正常回复，不产生增量事件
    end
    Note over Q,N: 全量期间仅缓存；加载完成握手后才创建发送协程
    Q->>N: 新数据唤醒空闲协程
    N->>S: 发送批次内连续 RESP 命令
    S->>S: 使用普通解析与执行路径，from_master=1
    S-->>N: 每条成功写入回复 +OK，网络层可合并回复
    N->>N: 边发送边收回复，校验全部回复
    N->>Q: 整批发送且回复收齐后释放队首
    Note over N: 空队列直接让出，无空闲心跳和断连轮询
```

批次最多 64 条命令，常规分配容量 256 KiB；单条较大命令可单独分配更大批次，单条上限 4 MiB。每从节点队列按已分配容量限制为 64 MiB，包含未确认批次。发送受阻时等待套接字事件，不为每条命令固定休眠。

从节点外部客户端写请求会被拒绝；来自主节点的写请求允许执行。当前 SET / MOD / DEL 只有实际返回 `+OK` 才被捕获，`+EXIST` 等回复不属于成功写入事件。

## 6. eBPF 增量转发与本机控制通道

```mermaid
sequenceDiagram
    participant M as 主节点
    participant B as uprobe / BPF
    participant R as ring buffer
    participant F as kvs_forwarder 独立进程
    participant S as 从节点 server_reader
    Note over M,F: 主节点可先启动；从节点请求同步时转发程序必须可用
    M->>F: Unix IPC REPL_HELLO，登记主节点 PID
    F->>F: 校验凭据及可执行文件；更新 BPF PID 映射
    F-->>M: HELLO 回复
    M->>F: REPL_REGISTER，注册一个从节点会话
    F-->>M: 分配 cookie 并回复
    M->>B: begin 调用 kvs_repl_probe，cookie 非零、数据为空
    B->>R: 开始缓存标记，FORCE_WAKEUP
    M->>M: 紧接 fork 生成快照
    R->>F: 消费标记，将对应会话设为 capturing
    loop 后续成功写入
        M->>B: 原始 RESP 按最多 4096 字节分片调用探针
        B->>B: 校验 PID 和长度；复制用户态数据
        B->>R: 普通数据事件，NO_WAKEUP
        R->>F: 有会话时每 5 ms 定时批量消费，也可由其他事件推进
        F->>F: 按 offset / total 重组命令，加入各 capturing 会话队列
    end
    Note over M,S: 全量传输与加载完成握手结束
    M->>F: REPL_READY，携带 cookie 和 SCM_RIGHTS 同步 TCP fd
    F->>F: 先消费待处理事件，再设 ready 并接管连接
    F-->>M: READY 回复
    M->>M: 关闭自己的 TCP fd 引用
    F->>S: 共用 repl_stream 状态机发送缓存和后续命令
    S-->>F: 批量返回各命令的 +OK
    F->>F: 完整校验回复后释放批次
```

本机控制通道为 `/tmp/kvstore-forwarder.sock`，类型 `AF_UNIX / SOCK_SEQPACKET`。fd 交接不会新建主从 TCP 连接，转发进程获得的是同一连接的描述符引用。

当前 BPF ring buffer 为 16 MiB。普通事件不主动唤醒，开始标记强制唤醒；注册会话存在时启用 5 ms 定时器，无会话时关闭定时器并等待控制连接事件。与 network 不同，eBPF 转发循环会推进空队列的共享状态机，因此当前仍可能发送约 1 秒间隔的 `ECHO OK` 心跳。

`--capture-only` 为性能诊断模式：BPF 入口立即返回，不复制数据、不提交或消费 ring buffer，不进行增量命令转发；不能用于正常维持主从一致性。

## 7. 消息速查

主从 TCP 上的整数均使用网络字节序。本机 IPC 和 BPF 事件使用本机固定宽度字段，不采用主从 TCP 的字节序转换。

| 消息 | 方向 | 内容 / 含义 |
|---|---|---|
| 身份 | 从 → 主 | 8 字节 `KVSYNC01` |
| 身份确认 | 主 → 从 | `SYNC_MAGIC = 0x4b565331`，4 字节 |
| 同步请求 | 从 → 主 | `sync_request`，36 字节：magic、mode、reserved=0、engine[16]、check[8] |
| 文件头 | 主 → 从 | `sync_file`，20 字节：magic、size_hi、size_lo、crc、incremental |
| sendfile 就绪 | 从 → 主 | `SYNC_RECEIVE_READY = 0x4b565232` |
| sendfile 内存收齐 | 从 → 主 | `SYNC_MEMORY_RECEIVED = 0x4b564433` |
| RDMA 描述符 | 双向 | 40 字节：QPN、rkey、地址高低位、LID、MTU、16 字节 GID |
| RDMA 就绪 | 双向 | uint32 值 1 |
| RDMA 批通知 / ACK | 主 → 从 / 从 → 主 | uint32 本批字节数，ACK 原样回显 |
| 文件写入结果 | 从 → 主 | uint32：1 成功、0 失败；不表示 fsync 或加载完成 |
| 加载完成 / 确认 | 从 → 主 / 主 → 从 | 都使用 `SYNC_MAGIC`，由当前协议阶段区分 |
| 增量命令 | 主或转发进程 → 从 | 原始 RESP，批次不添加独立网络包头 |
| 增量执行回复 | 从 → 发送者 | 每条 `+OK\r\n`，每条 5 字节；批量收齐才释放批次 |
| 本机 IPC | 主 ↔ 转发进程 | `repl_ipc`，16 字节：magic、op、cookie；magic 为 `0x4b564550` |

## 8. 失败与边界条件

- 当前只允许一个全量同步流程同时执行，增量会话上限为 16；新同步请求遇到忙状态会被拒绝。
- 全量传输、文件写入、fsync、CRC 或引擎加载失败时，不报告加载完成；从节点启动失败，不进入正常服务。
- network 队列溢出会标记会话失败并关闭连接方向；eBPF 检测到事件丢失或分片异常会使会话失效。不会静默丢弃后继续声称同步成功。
- 增量回复不是预期成功响应时视为失败；从节点上游失败会退出并要求重新全量同步，当前没有自动断点续传或自动重连。
- 复制是异步的，主节点给普通客户端的成功回复不等待从节点执行。加载完成握手也不是增量追平屏障。
- 完整接收内存按快照文件大小分配；RDMA 还要求相应注册内存额度。io_uring 写完之后才执行 fsync。

## 9. 对应代码

| 职责 | 文件 / 入口 |
|---|---|
| 连接分类、普通请求与增量回放 | `src/network/kvs_ntyco.c`：`server_reader` |
| 全量握手、sendfile、校验、线程交接 | `src/replication/fullsync.c` |
| 单 QP RDMA、完整内存注册、写文件 | `src/replication/rdma_write.c` |
| 快照 fork、引擎安装、成功写入捕获 | `src/kvstore.c` |
| 缓存边界、network 协程、IPC fd 交接 | `src/replication/incremental.c` |
| BPF 探针及事件提交 | `src/replication/capture.bpf.c` |
| eBPF 用户态消费、重组、转发 | `src/replication/forwarder.c` |
| 共用批量队列和收发状态机 | `src/replication/stream.c` |
| RDB 缓冲写、fsync 和 rename | `src/persist/kvs_pers.c` 及 `src/kvengine/` |
