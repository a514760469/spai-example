# Shopping Agent

`Shopping Agent` 是一个基于 Java 21、Spring Boot、Spring AI 和 Spring AI Alibaba Graph 构建的多 Agent 电商导购助手。

项目目标不是简单调用大模型 API，而是把 AI Agent 放进一个可运行、可恢复、可观测、可评测的工程化后端体系中：使用 MySQL 保存图执行 checkpoint，使用 Redis 承载商品与记忆向量索引，使用 MCP 接入电商 mock 服务，并通过 HITL、幂等账本、凭证隔离、SSE 流式协议把交易链路补齐。

## 亮点速览

| 维度 | 结果 |
| --- | --- |
| 多 Agent 编排 | Supervisor + 导购 / 交易 / 售后 三个子 Agent，条件边路由，MCP 工具层 |
| 中断可恢复 | HITL 中断态落 MySQL checkpoint，支持进程重启、多实例、跨进程恢复审批 |
| 检索质量 | 自建 15 条口语化评测集：**Recall@5 = 0.818，MRR = 0.883**（整串 LIKE 基线为 0） |
| 端到端质量 | 5 个 E2E 场景（HITL×2 / 长期记忆×2 / 凭证隔离×1）LLM 评审均分 **4.80 / 5** |
| 框架深度 | 定位并规避 graph-core 1.1.2.2 两处 fail-silent 行为，见[框架级问题](#框架级问题与规避) |
| 交易安全 | 凭证不进模型上下文、写操作幂等账本、事务化会话清理 |

---

## 核心能力

| 能力 | 说明 |
| --- | --- |
| 多 Agent 路由 | `intent_router` 将用户请求路由到 `guide-agent`、`trade-agent`、`after-sale-agent` |
| MCP 工具接入 | 通过 Spring AI MCP Client 接入 `MockEcomMCPServer`，调用商品、购物车、订单、支付、售后等工具 |
| HITL 人工确认 | 支付、取消订单、退货等风险动作会中断执行，等待用户批准、编辑参数或拒绝 |
| Checkpoint 恢复 | 父图和子 Agent 共享 `MysqlSaver`，中断态可从 MySQL checkpoint 重建 |
| RAG 语义检索 | 商品索引进 Redis Vector Store，支持 embedding 召回 + rerank 精排 |
| 长期记忆 | 会话结束后异步抽取持久事实，MySQL 作为权威存储，Redis 作为向量副本 |
| 凭证隔离 | Agent 不暴露 `sessionId`，工具调用前由系统自动注入登录凭证 |
| 幂等保护 | 写操作账本防止超时重试导致重复下单、重复支付、重复取消 |
| SSE 流式输出 | 前端可接收 `routing`、`tool_call`、`tool_result`、`interrupt`、`delta`、`done`、`error` 等类型化帧 |
| 可观测与评测 | Actuator/Prometheus 指标、RAG recall/MRR 评测、LLM-as-judge 端到端评测 |

---

## 技术栈

| 分类 | 技术 |
| --- | --- |
| 语言与框架 | Java 21、Spring Boot 3.5、Spring MVC、Reactor |
| AI 框架 | Spring AI、Spring AI Alibaba、Spring AI Alibaba Graph |
| 模型服务 | 阿里云百炼 DashScope，通过 `AI_DASHSCOPE_API_KEY` 配置 |
| 工具协议 | MCP，SSE transport |
| 状态存储 | MySQL，保存 Graph checkpoint、长期记忆、写操作账本、会话 KV |
| 向量检索 | Redis Vector Store |
| 持久层 | JDBC、MyBatis、MyBatis-Plus |
| 可观测 | Micrometer、Prometheus |
| 前端 | 原生 HTML/CSS/JS，SSE 流式聊天页面 |

---

## 架构概览

### 系统拓扑

```mermaid
flowchart TB
    FE["chat.html<br/>SSE 流式渲染"]

    subgraph APP["shopping-agent :8080"]
        CC["ChatController<br/>/chat/stream · /chat/resume"]
        subgraph G["StateGraph · shopping-supervisor"]
            IR["intent_router"]
            GA["guide-agent"]
            TA["trade-agent"]
            AS["after-sale-agent"]
            IR -->|GUIDE| GA
            IR -->|TRADE| TA
            IR -->|AFTER_SALE| AS
        end
        CI["CredentialInjectingToolCallback<br/>sessionId 自动注入 · schema 裁剪"]
        IDP["IdempotentToolCallback<br/>写操作幂等账本"]
        CC --> G
        GA --> CI
        TA --> CI
        AS --> CI
        CI --> IDP
    end

    FE -->|"POST /chat/stream · /chat/resume"| CC
    CC -->|"SSE 类型化帧"| FE

    IDP -->|"MCP over SSE"| MOCK["MockEcomMCPServer :8000"]
    MOCK --> BIZ["商品 · 购物车 · 订单 · 支付 · 售后"]

    G -.->|checkpoint| DB[("MySQL<br/>GRAPH_THREAD · GRAPH_CHECKPOINT<br/>user_memory · tool_write_ledger")]
    GA -.->|productRagSearch| RDS[("Redis Vector<br/>product-idx · user-memory-idx")]
```

### 一次 HITL 中断与恢复

```mermaid
sequenceDiagram
    autonumber
    participant U as 浏览器
    participant C as ChatController
    participant P as shopping-supervisor
    participant S as trade-agent
    participant M as MockEcomMCPServer
    participant DB as MySQL checkpoint

    U->>C: POST /chat/stream {threadId: T, message}
    C->>P: stream(inputs, config)
    P->>P: intent_router 路由 → TRADE
    P->>S: 执行 trade-agent（threadId = T_subgraph_trade-agent）
    S->>M: initiatePayment(...)
    M-->>S: 需要人工确认
    S->>DB: 写中断 checkpoint（父图 T，子图 T_subgraph_trade-agent）
    P-->>C: interrupt 帧
    C-->>U: SSE interrupt {feedbackId, 参数摘要}

    Note over U,DB: 审批可能发生在进程重启 / 换实例之后

    U->>C: POST /chat/resume {threadId: T, feedbacks: [APPROVED]}
    C->>P: updateState(T, 反馈) + stream(null, config)
    P->>DB: 读父 checkpoint T → next = trade-agent（ResumableSubGraphAction）
    P->>S: 重新执行子图节点（携 resume 标记）
    S->>DB: 读子图 checkpoint T_subgraph_trade-agent
    S->>M: 继续执行 initiatePayment
    M-->>S: 支付成功
    S-->>P: 结果合并回父状态
    P-->>C: delta / done 帧
    C-->>U: SSE done
```

### 状态与存储键

| 数据 | 存储 | Key / 表 |
| --- | --- | --- |
| 父图 checkpoint | MySQL | `GRAPH_CHECKPOINT`，threadId = `T` |
| 子图 checkpoint | MySQL | threadId = `T_subgraph_<agentName>` |
| 长期记忆（权威） | MySQL | `user_memory` |
| 长期记忆（向量副本） | Redis | `user-memory-idx` |
| 商品向量索引 | Redis | `product-idx` |
| 写操作幂等账本 | MySQL | `tool_write_ledger` |
| 父会话列表 | MySQL | `GRAPH_THREAD` |

<details>
<summary>文本版拓扑（终端环境备用）</summary>

```text
浏览器 /chat.html
      |
      | POST /chat/stream  /  POST /chat/resume
      v
+--------------------------------------------------------------+
| shopping-agent :8080                                         |
|                                                              |
| StateGraph: shopping-supervisor                              |
|   START -> intent_router -> GUIDE / TRADE / AFTER_SALE       |
|                                                              |
| guide-agent       trade-agent       after-sale-agent         |
|   |                 |                   |                    |
|   |  MCP ToolCalls  |  HITL Hooks       |  HITL Hooks        |
|   +-----------------+-------------------+                    |
|             |                                                |
|             | CredentialInjectingToolCallback                |
|             | IdempotentToolCallback                         |
|             v                                                |
| MCP Client -> MockEcomMCPServer :8000                        |
+------------------------------|-------------------------------+
                               v
                  商品、购物车、订单、支付、售后 mock API

外部依赖：
  MySQL:  GRAPH_THREAD / GRAPH_CHECKPOINT / user_memory / tool_write_ledger / store kv
  Redis:  product-idx / user-memory-idx
  DashScope: chat、embedding、rerank
```

</details>

---

## 依赖服务

本项目启动前需要准备：

| 服务 | 默认地址 | 用途 |
| --- | --- | --- |
| MySQL | `localhost:3307/spai` | Graph checkpoint、长期记忆、幂等账本、会话 KV |
| Redis | `localhost:6379` | 商品向量索引、用户记忆向量索引 |
| MockEcomMCPServer | `localhost:8000` | 电商 MCP 工具与商品 REST 数据源 |
| DashScope | 公网 | 模型对话、embedding、rerank |

当前代码中的电商 MCP 后端基于开源项目 `MockEcomMCPServer` 改造，并本地化为中国市场、人民币价格和本地交易场景。个人改造仓库：

```text
git@github.com:a514760469/MockEcomMCPServer.git
```

---

## 部署 MockEcomMCPServer

### 方式一：本地源码运行，推荐

适合快速跑通 shopping-agent。默认 dev profile 使用 H2 文件库，不额外依赖 PostgreSQL。

```bash
git clone git@github.com:a514760469/MockEcomMCPServer.git
cd MockEcomMCPServer

mvn clean package -DskipTests
java -jar target/mcp-server-1.0.0-SNAPSHOT.jar --server.port=8000
```

启动后验证：

```bash
curl http://localhost:8000/actuator/health
curl "http://localhost:8000/api/v1/products?page=0&size=1"
```

如果本机没有 SSH 权限，可以改用 HTTPS：

```bash
git clone https://github.com/a514760469/MockEcomMCPServer.git
```

### 方式二：Docker Compose

MockEcomMCPServer 仓库自带的 `docker-compose.yml` 默认把应用端口映射到宿主机 `8080`，并附带 PostgreSQL。

```bash
git clone git@github.com:a514760469/MockEcomMCPServer.git
cd MockEcomMCPServer

mvn clean package -DskipTests
docker compose up --build
```

如果使用 Docker 的 `8080` 端口，需要同步修改 shopping-agent 的 MCP 地址和商品 REST 地址：

```yaml
spring:
  ai:
    mcp:
      client:
        sse:
          connections:
            ecom-mock:
              url: "http://localhost:8080"
              sse-endpoint: "/sse"

product:
  base-url: http://localhost:8080
```

如果希望继续使用 shopping-agent 默认的 `8000`，建议使用“方式一”直接以 `--server.port=8000` 启动 jar，或自行覆盖 Docker 端口映射。

---

## 准备本地环境

### MySQL

创建空库即可，图 checkpoint 与业务表会在启动过程中初始化或由框架维护：

```sql
CREATE DATABASE IF NOT EXISTS spai DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

当前 `application.yaml` 默认连接：

```text
jdbc:mysql://localhost:3307/spai
```

### Redis

默认连接：

```text
127.0.0.1:6379
```

本项目使用两个 Redis 索引：

| 索引 | prefix | 用途 |
| --- | --- | --- |
| `product-idx` | `product:` | 商品语义索引 |
| `user-memory-idx` | `memory:` | 长期记忆向量索引 |

### DashScope API Key

```bash
export AI_DASHSCOPE_API_KEY=<your-dashscope-api-key>
```

---

## 本地配置建议

仓库内 [application.yaml](src/main/resources/application.yaml) 适合本地开发，但不建议把真实密码、平台密钥直接提交到公开仓库。

推荐新增本地覆盖文件：

```text
src/main/resources/application-local.yaml
```

示例：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3307/spai?characterEncoding=UTF-8&useSSL=false&allowPublicKeyRetrieval=true
    username: ${MYSQL_USER:root}
    password: ${MYSQL_PASSWORD}
  data:
    redis:
      host: 127.0.0.1
      port: 6379
      password: ${REDIS_PASSWORD}

shopping.mock.platform-secret: ${MOCK_PLATFORM_SECRET}

product:
  base-url: http://localhost:8000

spring.ai.mcp.client.sse.connections.ecom-mock.url: http://localhost:8000
```

启动时激活 `local` profile：

```bash
export AI_DASHSCOPE_API_KEY=<your-dashscope-api-key>
export MYSQL_PASSWORD=<your-mysql-password>
export REDIS_PASSWORD=<your-redis-password>
export MOCK_PLATFORM_SECRET=<must-match-mock-server-secret>

mvn -pl shopping-agent -am package -DskipTests
java -jar shopping-agent/target/shopping-agent-1.0.0.jar --spring.profiles.active=local
```

`shopping.mock.platform-secret` 必须和 MockEcomMCPServer 的 `app.mock.platform-secret` 保持一致，否则 `serverToServerLogin` 无法通过平台校验。

---

## 启动 Shopping Agent

在项目根目录执行：

```bash
export AI_DASHSCOPE_API_KEY=<your-dashscope-api-key>

mvn -pl shopping-agent -am spring-boot:run -Dspring-boot.run.profiles=local
```

如果不需要本地覆盖，也可以直接使用默认配置：

```bash
mvn -pl shopping-agent -am spring-boot:run
```

启动成功后访问：

```text
http://localhost:8080/chat.html
```

---

## 初始化商品 RAG 索引

第一次使用语义推荐前，需要从 MockEcomMCPServer 拉取商品目录并写入 Redis 向量索引：

```bash
curl -X POST http://localhost:8080/rag/reindex
curl http://localhost:8080/rag/stats
```

预期返回类似：

```json
{
  "documentCount": 400,
  "indexName": "product-idx"
}
```

如果修改了 [VectorStoreConfiguration](src/main/java/ai/lifo/spai/shopping/config/VectorStoreConfiguration.java) 中的 metadata 字段，需要先删除旧索引再重启：

```bash
redis-cli -a <your-redis-password> FT.DROPINDEX product-idx
redis-cli -a <your-redis-password> FT.DROPINDEX user-memory-idx
```

然后重新启动 shopping-agent 并执行 `/rag/reindex`。

---

## HTTP API

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `POST` | `/chat/stream` | 发送一轮对话，返回 SSE 流 |
| `POST` | `/chat/resume` | 对 HITL 中断动作提交审批、编辑或拒绝结果 |
| `GET` | `/chat/threads` | 查询父会话列表 |
| `GET` | `/chat/history` | 查询指定会话历史 |
| `DELETE` | `/chat/history` | 删除指定会话及其父/子 checkpoint |
| `POST` | `/rag/reindex` | 重建商品语义索引 |
| `GET` | `/rag/stats` | 查看商品索引状态 |
| `GET` | `/actuator/prometheus` | Prometheus 指标端点 |

### 发起对话

```bash
curl -N -X POST http://localhost:8080/chat/stream \
  -H "Content-Type: application/json" \
  -d '{
    "threadId": "demo-thread-1",
    "message": "想送女朋友生日礼物，200块以内，有什么推荐"
  }'
```

SSE 帧类型：

```text
routing
tool_call
tool_result
interrupt
delta
done
error
```

### HITL 恢复

当 `/chat/stream` 返回 `interrupt` 帧后，根据 `feedbacks[].id` 调用 `/chat/resume`：

```bash
curl -N -X POST http://localhost:8080/chat/resume \
  -H "Content-Type: application/json" \
  -d '{
    "threadId": "demo-thread-1",
    "feedbacks": [
      {
        "id": "<interrupt-feedback-id>",
        "result": "APPROVED"
      }
    ]
  }'
```

支持的 `result`：

| 值 | 含义 |
| --- | --- |
| `APPROVED` | 批准原工具参数执行 |
| `EDITED` | 使用 `arguments` 字段覆盖原参数后执行 |
| `REJECTED` | 拒绝执行，并把 `reason` 反馈给模型 |

示例：编辑参数。

```json
{
  "threadId": "demo-thread-1",
  "feedbacks": [
    {
      "id": "<interrupt-feedback-id>",
      "result": "EDITED",
      "arguments": "{\"productId\":\"...\",\"quantity\":1}"
    }
  ]
}
```

示例：拒绝操作。

```json
{
  "threadId": "demo-thread-1",
  "feedbacks": [
    {
      "id": "<interrupt-feedback-id>",
      "result": "REJECTED",
      "reason": "暂时不要支付"
    }
  ]
}
```

---

## Agent 分工

### guide-agent

负责商品发现与推荐，挂载工具包括：

```text
searchProducts
filterProducts
getFilters
getSortOptions
getProductDetails
getProductReviews
getDeliveryTime
getWishlist
addToWishlist
productRagSearch
loginByPhoneNumber
recallUserMemory
```

### trade-agent

负责购物车、结算、地址和支付，挂载工具包括：

```text
searchProducts
getProductDetails
addToCart
getCart
checkout
getAddresses
selectAddress
initiatePayment
getPaymentStatus
loginByPhoneNumber
```

其中 `initiatePayment` 会触发 HITL 审批。

### after-sale-agent

负责订单、物流、退换货、评价和工单，挂载工具包括：

```text
getOrders
getOrderDetails
cancelOrder
returnOrderItem
getShipments
sendDeliveryOtp
submitProductReview
submitShipmentReview
getTickets
getTicketDetails
createTicket
addTicketComment
loginByPhoneNumber
```

其中 `cancelOrder` 和 `returnOrderItem` 会触发 HITL 审批。

---

## 关键设计说明

### 1. 为什么父图和子 Agent 共用 MysqlSaver？

HITL 中断发生在子 Agent 内部，但恢复入口在父图。共用同一个 `MysqlSaver` 后：

- 父线程 checkpoint 的 `next` 可以指向被中断的子 Agent；
- 子 Agent checkpoint 落在 `{threadId}_subgraph_{agentName}`；
- 进程重启后，仍可以从 MySQL 重建待审批状态。

### 2. 为什么凭证不直接暴露给模型？

电商 MCP 工具通常需要 `sessionId`，但模型不应该知道、复述或篡改真实凭证。

本项目通过 `CredentialInjectingToolCallback` 在工具执行前自动注入 `sessionId`，并裁剪工具 schema，让模型只看到业务参数。

### 3. 为什么写操作需要账本？

Agent 调用工具可能遇到网络超时、SSE 中断或模型重试。对于下单、支付、取消、退货这类写操作，超时不能直接等价为失败，因为服务端可能已经执行成功。

`IdempotentToolCallback` 使用 `tool_write_ledger` 记录：

```text
IN_FLIGHT -> SUCCESS
IN_FLIGHT -> UNKNOWN
IN_FLIGHT -> released
```

重复业务键命中已缓存结果时直接回放，避免重复扣款或重复下单。

### 4. 为什么 RAG 需要独立 reindex？

商品语义索引来自 MockEcomMCPServer 的 REST 商品目录。Agent 的 `productRagSearch` 只查 Redis Vector Store，不直接查 Mock 服务端数据库。

因此启动后需要执行一次：

```bash
curl -X POST http://localhost:8080/rag/reindex
```

---

## 框架级问题与规避

以下结论针对 `spring-ai-alibaba-graph-core:1.1.2.2`，通过依赖字节码反编译 + 运行时断点调试确认，非文档转述。

### 1. `OverAllState.input()` 静默丢弃未注册 key

**现象**：HITL 恢复时，checkpoint 里明明有反馈值，节点里 `state.value(...)` 读到 empty，且无任何异常和日志。

**根因**：`input(Map)` 用 `filter(keyStrategies::containsKey)` 过滤，未注册的 key 被直接丢弃：

```java
input.keySet().stream()
    .filter(key -> keyStrategies.containsKey(key))
    .forEach(key -> this.data.put(key, keyStrategies.get(key).apply(value(key, null), input.get(key))));
```

更隐蔽的是两条合并路径语义相反：

| 路径 | 入口 | 未知 key 处理 |
| --- | --- | --- |
| 注入 | `CompiledGraph.updateState` → `OverAllState.updateState`（静态） | 默认 `REPLACE`，照写 |
| 恢复 | `GraphRunnerContext` → `OverAllState.input()`（实例） | 静默丢弃 |

于是出现"**写得进 checkpoint、读不出来**"的静默失败。

**规避**：`HumanFeedbackDispatcher.STATE_KEY` 统一为常量；父图与子图的 `KeyStrategyFactory` **都**注册该 key（两处都不可省）；启动时断言 `keyStrategyMap` 覆盖全部业务 key。

### 2. `node_async()` 包装丢失 `InterruptableAction`

**根因**：`node_async(NodeActionWithConfig)` 返回纯 lambda，不实现 `InterruptableAction`；而 `NodeExecutor` 通过 `action instanceof InterruptableAction` 判断是否可中断——检查不通过，`interrupt()` 永不触发，且无提示。

**规避**：直接注册实现 `InterruptableAction` 的节点实例，或使用会保留该接口的 `of(...)` 包装。

### 3. 子图中断恢复的三条隐式契约

| 契约 | 不满足时 |
| --- | --- |
| 父子图注入**同一个** `CheckpointSaver` 实例（框架以 `==` 引用比较判定） | 子图 threadId 不加 `_subgraph_` 后缀：单个子图可能看似正常，多个子图会共用父线程、checkpoint 互相覆盖 |
| 子图 threadId 为 `{父threadId}_subgraph_{节点名}` | 恢复时找不到子图 checkpoint |
| resume 必须由父图发起 | 直接恢复子图会丢失父图后续流程与状态合并 |

**规避**：父子图共享同一个 `MysqlSaver` bean（本项目的做法），并在启动时断言。

---

## 评测

### RAG 召回（15 条人工标注评测集）

| 链路 | Recall@5 | MRR |
| --- | --- | --- |
| embedding 召回 + rerank 精排 | **0.818** | **0.883** |
| 系统原有整串 LIKE 检索（基线） | 0.000 | 0.000 |

- **评测集**：15 条口语化查询（如"岳父爱喝茶，过节拎什么有面子"），金标为真实商品目录内人工标注的商品 ID，非商品名查询
- **指标定义**：`Recall@5 = |top5 ∩ gold| / min(5, |gold|)`；`MRR = 首个命中名次的倒数，15 条取平均`
- **被测入口**：`ProductRagSearchTool`，即模型实际看到的内容
- **复现**：`mvn -pl shopping-agent test -Dtest=RagRecallEvalTest`
- **已知短板**：1 条长尾查询零命中；基线为整串 LIKE 而非分词 / BM25，代表系统现状而非理论下限

### 端到端（LLM-as-judge）

| 场景 | 类别 | 程序断言 | LLM 评审 | 得分 |
| --- | --- | --- | --- | --- |
| hitl-payment-approve | HITL | PASS | PASS | 5.0 |
| hitl-cancel-reject | HITL | PASS | PASS | 5.0 |
| memory-extract | 长期记忆 | PASS | PASS | 5.0 |
| memory-recall | 长期记忆 | PASS | PASS | 5.0 |
| orders-after-login | 凭证隔离 | PASS | PASS | 4.0 |

均分 **4.80 / 5**。复现：`mvn -pl shopping-agent test -Dtest=AgentE2eEvalTest`

> LLM 评审为另一个模型按 rubric 打分，与 Recall 这类确定性指标性质不同，存在随机性。

---

## 测试

### 单元测试

只跑不依赖外部服务的核心单元测试：

```bash
mvn -pl shopping-agent test \
  -Dtest=ChatControllerTest,ChatHistoryServiceTest \
  -DfailIfNoTests=false
```

### RAG 召回评测

需要 MySQL、Redis、MockEcomMCPServer 和 DashScope API Key 全部可用。该测试会真实调用 embedding 和 rerank，消耗模型额度。

```bash
mvn -pl shopping-agent test \
  -Dtest=RagRecallEvalTest \
  -DfailIfNoTests=false
```

### 端到端 LLM-as-judge 评测

需要完整外部依赖。该测试会真实运行多轮 Agent、HITL、记忆和凭证链路，消耗模型额度。

```bash
mvn -pl shopping-agent test \
  -Dtest=AgentE2eEvalTest \
  -DfailIfNoTests=false
```

只跑部分场景：

```bash
mvn -pl shopping-agent test \
  -Dtest=AgentE2eEvalTest \
  -Deval.scenarios=rag \
  -DfailIfNoTests=false
```

可用过滤关键词包括：

```text
route
rag
hitl
memory
orders
```

---

## 常见问题

### MCP 工具列表为空

检查：

```bash
curl http://localhost:8000/sse
curl http://localhost:8080/actuator/health
```

确认 MockEcomMCPServer 已启动，并且 shopping-agent 的：

```yaml
spring.ai.mcp.client.sse.connections.ecom-mock.url
```

指向正确端口。

### 登录成功但后续工具提示缺少凭证

检查 `shopping.mock.platform-secret` 是否与 MockEcomMCPServer 的 `app.mock.platform-secret` 一致。

### RAG 检索不可用

先确认 Mock 服务能返回商品：

```bash
curl "http://localhost:8000/api/v1/products?page=0&size=1"
```

再重建索引：

```bash
curl -X POST http://localhost:8080/rag/reindex
```

如果 Redis 索引字段变更过，需要先删除：

```bash
FT.DROPINDEX product-idx
FT.DROPINDEX user-memory-idx
```

### MockEcomMCPServer 重启或重建后 shopping-agent 工具异常

当前 shopping-agent 使用 MCP SSE client。Mock server 的 SSE 连接被服务端重建切断后，客户端可能保持半连接状态。遇到这种情况，重启 shopping-agent 会重新建立 MCP 连接。

### 前端历史删除后仍然看到旧会话

确认后端删除请求成功：

```bash
curl -X DELETE "http://localhost:8080/chat/history?threadId=<threadId>"
curl http://localhost:8080/chat/threads
```

删除逻辑会同时删除父线程和 `{threadId}_subgraph_*` 子线程。

---

## 项目结构

```text
shopping-agent/
├── pom.xml
├── src/main/java/ai/lifo/spai/shopping/
│   ├── ShoppingAgentApplication.java
│   ├── config/
│   │   ├── AgentConfiguration.java
│   │   ├── VectorStoreConfiguration.java
│   │   ├── StoreConfiguration.java
│   │   └── ExcludeBeanDefinitionPostProcessor.java
│   ├── controller/
│   │   ├── ChatController.java
│   │   ├── RagController.java
│   │   └── GraphExecutionController.java
│   ├── graph/
│   │   └── IntentRouterNode.java
│   ├── history/
│   │   └── ChatHistoryService.java
│   ├── mapper/
│   │   ├── GraphThreadMapper.java
│   │   ├── ToolWriteLedgerMapper.java
│   │   └── UserMemoryMapper.java
│   ├── memory/
│   │   ├── MemoryService.java
│   │   ├── MemoryExtractionService.java
│   │   ├── MemoryRecallTool.java
│   │   └── UserProfileHook.java
│   ├── rag/
│   │   ├── ProductIndexService.java
│   │   └── ProductIndexServiceImpl.java
│   ├── store/
│   │   ├── MysqlStore.java
│   │   └── LedgerStore.java
│   ├── creds/
│   │   ├── CredentialStore.java
│   │   ├── CredentialInjectingToolCallback.java
│   │   └── IdempotentToolCallback.java
│   └── tool/
│       ├── LoginTool.java
│       └── ProductRagSearchTool.java
├── src/main/resources/
│   ├── application.yaml
│   └── static/chat.html
└── src/test/java/ai/lifo/spai/shopping/
    ├── controller/
    ├── history/
    ├── rag/
    ├── eval/
    ├── creds/
    └── store/
```



## 限制与后续


| 限制 | 说明 | 后续 |
| --- | --- | --- |
| 单机部署 | 未做多实例压测与一致性验证；多实例恢复是设计目标，未做长时间稳定性验证 | 补多实例并发审批场景测试 |
| 评测集规模小 | RAG 评测仅 15 条，单条用例翻转约影响 ±5 个点 | 扩到 30~50 条，并补分词 / BM25 基线 |
| HITL 单级审批 | 只有一级人工确认，无多级审批流 | 引入审批链与超时策略 |
| 记忆抽取为异步 best-effort | 失败不回滚，不阻塞主流程 | 增加抽取失败重试与人工校正入口 |
| Mock 交易 | 金额、订单、支付状态均来自 mock 服务 | — |

---

## 说明

本项目是面向学习和演示的 mock 电商 Agent，不接真实支付、真实物流或真实用户数据。交易链路中的金额、订单、支付状态均来自 MockEcomMCPServer，仅用于验证 Agent 工程化流程。
