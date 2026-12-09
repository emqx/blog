HiveMQ 将于 **2026 年 12 月 31 日** 正式停用其 Cloud Serverless 免费版（Free）和按量付费版（Pay As You Go）。目前正在使用这两款服务运行 MQTT 业务的用户，需要在截止日期前将设备和应用程序迁移至其他 MQTT Broker。

对于依赖 HiveMQ Cloud Serverless 的开发者和企业而言，这一变动意味着计划外的迁移工作、额外的开发成本，以及紧迫的选型评估时间。无论是小型项目还是生产环境部署，更换 MQTT Broker 都需要周密规划，对于依赖持续稳定连接的业务来说更是如此。

好在更换 Broker 并不意味着要重写应用代码或自建运维基础设施。通过 EMQX Cloud 提供的全托管 MQTT 云服务及灵活部署方案，用户可以高效完成平滑过渡。近期，我们收到了大量将其作为替代方案的咨询，也一直在协助开发者和企业评估需求、推进迁移。

## HiveMQ Cloud Serverless 停服详情

根据 HiveMQ 官方发布的[生命周期终止（EOL）公告](https://docs.hivemq.com/hivemq-cloud/serverless-end-of-life.html)，Serverless 免费版和按量付费版集群均将在 **2026 年 12 月 31 日** 正式下线。现有用户需重点关注以下事项：

- **停止创建新集群**：目前已无法新建 Serverless 集群，也无法将现有集群升级至按量付费版。
- **MQTT 连接中断**：截止日期后，仍连接在受影响集群上的设备和应用将彻底断开连接。
- **集群数据永久删除**：包括保留消息（Retained Messages）、客户端会话、访问凭证及权限配置在内的所有数据将被永久清除。
- **需手动完成迁移**：平台不提供自动迁移工具，用户需自行迁移客户端、配置信息及需要保留的数据。

HiveMQ 为符合条件的用户提供了为期 12 个月的自托管企业版（Self-managed Enterprise Broker）免费许可，但限制在 100 并发连接和每秒 100 条消息以内；用户也可以考虑升级至 HiveMQ 的其他付费托管方案。不过，对于当初为了省去运维麻烦而选择 Serverless 的团队来说，转向自托管部署显然并不是一个好的选择。

## EMQX Cloud：免运维、零重构的替代方案

对于 HiveMQ Cloud Serverless 用户而言，眼下的核心诉求很明确：找到一个稳定可靠、无需重构现有应用、且不增加额外运维复杂度的替代方案。

EMQX Cloud 是由 EMQ 推出的全托管多云 MQTT 消息服务平台，目前已服务全球 1,500 多家企业客户，连接设备总数超过 5 亿台。

EMQX Cloud 的以下核心优势能够帮助用户轻松实现平滑迁移：

### **延续全托管体验，告别运维负担**

迁移后完全无需自行采购服务器、部署 Broker 软件或处理底层升级。EMQX Cloud 负责底层基础设施的全生命周期管理，让你的团队专注于设备接入、应用开发和物联网数据价值挖掘。

### **兼容现有 MQTT 客户端，降低改造成本**

EMQX Cloud 完整支持 MQTT 3.1、3.1.1 和 5.0 协议，涵盖发布/订阅、QoS、保留消息、共享订阅等标准特性。由于底层协议一致，你可以沿用现有的 MQTT 客户端和 SDK，无需针对新协议重写应用。 在迁移时，只需更新 Broker 连接地址、认证凭证，并根据实际情况调整 TLS 或权限配置。

> 建议在正式切换生产流量前，针对平台特有的细微行为差异进行充分测试。

### **内置数据集成，打通更多业务系统**

如果你的业务不仅限于消息收发，EMQX Cloud 还内置了强大的数据处理与集成能力。根据所选的部署版本，你可以直接对 MQTT 消息进行过滤、转换，并将其路由至各类数据库、数据分析平台、云服务及其他业务系统中，无需从零开发数据管道。这些能力可以伴随业务增长随时启用，眼下你也可以先从最基础的 MQTT 连接开始。

## 如何选择合适的 EMQX Cloud 部署方案？

从 HiveMQ Cloud Serverless 迁移至 EMQX Cloud，以下两种部署方案最值得考虑：

### **EMQX Cloud Serverless**

适合小型项目、开发测试环境以及流量波动较大的应用，具备以下特点：

- **按量计费**：提供每月免费额度，超出后按实际用量付费
- **连接规模**：支持最高 1,000 个并发连接
- **安全连接**：支持基于 TLS 和安全 WebSocket（WSS）的 MQTT 连接
- **开箱即用**：一键创建部署，快速接入现有 MQTT 客户端进行测试

> Serverless 版在连接数、消息吞吐量、订阅数及连接方式上设有一定配额限制，迁移前请务必确认你的业务负载处于限制范围内。详情请查看：[https://docs.emqx.com/zh/cloud/latest/create/restriction.html](https://docs.emqx.com/zh/cloud/latest/create/restriction.html)

### **EMQX Cloud Dedicated Flex**

适合需要更大容量、独享基础设施，或对网络隔离与数据集成有更高要求的生产级应用，提供：

- **资源隔离**：独享的 MQTT 集群计算与存储资源
- **弹性扩展**：灵活可调的连接数与消息吞吐容量
- **企业级安全**：支持更高级的身份认证与访问控制策略
- **私网连接**：支持 VPC 对等连接等私有网络能力
- **深度集成**：提供更丰富的数据处理与外部系统集成组件

具体选择 Serverless 还是 Dedicated Flex，取决于你的实际业务负载、并发规模以及功能需求。

详细规格与价格的对比请查看：[https://www.emqx.com/en/pricing](https://www.emqx.com/en/pricing)

## 迁移前的准备工作

在正式切换前，建议先全面梳理当前的业务负载，评估新平台的部署规格需求，并列出需要保留的配置项和 Broker 侧数据。

同时，强烈建议在现有 HiveMQ 集群仍在运行期间，并行搭建并测试 EMQX Cloud 新环境，以此最大限度降低业务中断风险。

## 在 12 月 31 日前完成切换

距离 12 月 31 日的最终期限已越来越近，现在正是启动迁移规划的最佳时机。尽早行动能为你留出充足的时间评估方案、完成测试并平稳切换，避免产生不必要的业务中断。

我们的技术团队随时准备为您提供支持，协助您评估并匹配最适合的部署方案。

更多详情欢迎访问：[https://go.emqx.com/hivemq-cloud-migration](https://go.emqx.com/hivemq-cloud-migration)

<section class="promotion">
    <div>
        咨询 EMQ 技术专家
    </div>
    <a href="https://www.emqx.com/zh/contact?product=solutions" class="button is-gradient">联系我们 →</a>
</section>
