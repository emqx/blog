量子计算正在推动全球密码基础设施进入新的演进阶段。对物联网而言，今天部署的设备可能持续运行十年以上，今天传输的工业数据、车辆遥测和业务信息也可能在多年后仍具备敏感性。如何保护这些数据，同时避免对现有设备和业务造成影响，是下一代 MQTT 云服务需要面对的挑战。

EMQX Cloud 支持为有后量子安全需求的客户启用**混合后量子 TLS 1.3**。通过升级客户现有部署的服务端组件，所有现有部署版本均可获得该项能力。

## 为什么物联网需要提前布局后量子安全？

RSA 和椭圆曲线密码是当前公钥密码基础设施的重要组成部分。未来具备足够规模的容错量子计算机可能削弱这些算法的安全性。尤其值得关注的是「现在收集，未来解密」（Harvest Now, Decrypt Later，HNDL）：**攻击者可能保存今天的加密通信，待未来具备相应计算能力时再尝试解密**。

即使现有 TLS 连接使用具备前向保密性的传统 ECDHE 密钥交换，未来的量子计算仍可能威胁其密钥交换安全。因此，对于工业物联网、车联网、能源基础设施等具有长设备生命周期或长期数据保密要求的场景，提前准备比事后升级更有价值。

## 后量子密码正在加速走向应用

2024 年 8 月，NIST（National Institute of Standards and Technology，美国国家标准与技术研究院） 正式发布 FIPS（Federal Information Processing Standards，联邦信息处理标准）203，将 ML-KEM（Module-Lattice-Based Key-Encapsulation Mechanism，模块格密钥封装机制）标准化。随着全球云服务、网络基础设施及安全行业加速推进后量子密码迁移，PQC 正从技术研究走向实际应用。

紧随这一趋势，目前，EMQX Cloud 已支持根据需求为现有部署升级启用混合后量子 TLS 能力，为客户提供面向未来的 MQTT 通信安全保障。

## EMQX Cloud 将如何支持后量子加密？

### 混合后量子 TLS 1.3

EMQX Cloud 提供的混合密钥交换算法为 X25519MLKEM768，将传统 X25519 椭圆曲线密钥交换与 NIST 标准化的 ML-KEM-768 结合起来。在符合设计假设的实现中，只要两种机制中至少一种保持安全，组合后的密钥交换即可保有相应保护。

预期通信路径：

`MQTT 客户端 / IoT 设备 → TLS 1.3（X25519MLKEM768） → EMQX Cloud MQTT TLS 接入端点`

混合密钥交换发生在 TLS 握手阶段，后续 MQTT 消息仍通过 TLS 对称加密通道传输。MQTT 3.1.1、MQTT 5.0、Topic、QoS、发布订阅及现有认证机制不需要因密钥交换升级而改变。

EMQX Cloud 可以通过升级部署侧的服务端组件，为所有现有部署版本启用 X25519MLKEM768 混合密钥交换。客户需要确保客户端 TLS 库支持 TLS 1.3 和 X25519MLKEM768，并在客户端配置中启用或优先使用该密钥交换组。客户端不具备相应能力时，仍可按部署 TLS 策略使用传统密钥交换，但该连接不会获得混合后量子密钥交换保护。

### 密钥交换与身份认证的边界

混合密钥交换主要保护传输机密性，并不使 RSA/ECDSA 证书自动获得抗量子身份认证能力。ML-DSA、证书信任体系和双向 TLS（mTLS）属于独立的身份认证与数字签名迁移范畴，不属于本文介绍的混合密钥交换能力。

本文介绍的混合密钥交换保护 MQTT 客户端至云端 TLS 终结点之间的传输机密性，不等同于 MQTT 发布者至订阅者的端到端应用层加密，也不代表控制台、数据集成、存储和全部内部链路已具备 PQC 能力。

## 如何启用混合后量子 TLS 1.3

客户可以联系 EMQX Cloud 技术支持团队申请升级。我们将确认部署情况、客户端兼容性，并为所有现有部署版本安排所需的服务端升级。

该能力可通过升级现有部署的服务端组件启用，不要求客户迁移到某个特定部署版本。启用前，请先确认客户端 TLS 实现支持 X25519MLKEM768。

### 1. 检查客户端 TLS 能力

| 客户端环境 | 建议 |
| --- | --- |
| OpenSSL 生态（C/C++、部分 Python 等） | 使用受支持且已更新安全补丁的 OpenSSL 3.5 或更新兼容版本；确认应用实际链接或加载的密码库及其支持的密钥交换组 |
| Go MQTT 客户端 | Go 1.24 引入默认的 X25519MLKEM768 支持；生产环境选用仍受维护的 Go 版本，检查 TLS 配置没有禁用混合组 |
| Java、Node.js、移动端及嵌入式设备 | 核实实际 TLS provider、SDK 或固件是否支持 TLS 1.3 和 X25519MLKEM768，不仅查看 MQTT SDK 版本 |
| 旧设备 | 无须立即更换设备；按部署安全策略继续使用兼容的传统 TLS，并制定固件升级计划 |

对于不具备 PQC 能力的终端，可评估通过支持 PQC 的边缘网关连接云端；此时保护范围仅限网关至云端的连接，终端至网关的链路需要独立保护。

### 2. 保持现有 MQTT 连接方式

完成部署侧升级后，客户继续使用控制台概览页提供的完整连接域名、TLS 端口、CA 证书及现有 MQTT 认证信息。Serverless 版本的 MQTT TLS 端口为 8883；Dedicated Flex 和 BYOC 以部署实际 TLS 配置为准。

启用混合密钥交换通常不需要修改 MQTT Topic、业务逻辑或用户名密码，也不需要仅为此更换现有 RSA/ECDSA 服务器证书。客户仍需启用 CA 和主机名校验，并配置正确的 SNI。关键是客户端必须支持并实际协商 X25519MLKEM768；仅支持 TLS 1.3 并不代表客户端已经使用后量子密钥交换。请根据所使用的 TLS 库配置密钥交换组。

### 3. 对比升级前后的 TLS 密钥交换结果

先执行以下命令记录当前 TLS 连接的基线。联系 EMQX Cloud 技术支持完成部署侧升级后，在相同客户端、网络路径、域名和端口再次执行。对比实际协商的密钥交换组，即可确认连接是否使用了混合后量子算法。

**客户端要求：**测试端需要 OpenSSL 3.5 或更新版本，该版本开始支持 ML-KEM 和 X25519MLKEM768。Ubuntu 24.04 默认系统 OpenSSL 属于 3.0 系列，不能用于验证该混合算法。请使用独立的 OpenSSL 3.5+ 测试环境或容器，请勿为了测试直接替换系统 OpenSSL。

先检查客户端版本和是否具备目标算法：

```shell
openssl version
openssl list -tls1_3 -tls-groups | grep -i MLKEM
```

升级前运行并保存完整输出；升级后对同一端点执行完全相同的命令：

```shell
HOST=your-deployment.example.com
PORT=8883
CA_FILE=./ca.pem

# Before the server-side upgrade, use GROUP=X25519.
# After the upgrade, change it to GROUP=X25519MLKEM768.
GROUP=X25519

openssl s_client \
  -connect "${HOST}:${PORT}" \
  -servername "${HOST}" \
  -tls1_3 \
  -groups "${GROUP}" \
  -CAfile "${CA_FILE}" \
  -verify_hostname "${HOST}" \
  -verify_return_error \
  -brief </dev/null 2>&1
```

请将域名、端口和 CA 文件替换为部署实际连接信息。Dedicated Flex 和 BYOC 应使用各自配置的 TLS 端口；Serverless 通常使用 8883。

**升级前（GROUP=X25519）：**

如果证书验证和 TLS 握手正常，通常会看到传统密钥交换结果，例如：

```
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Verification: OK
Peer Temp Key: X25519, 253 bits
```

**升级后（GROUP=X25519MLKEM768）：**

预期看到：

```
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Verification: OK
Negotiated TLS1.3 group: X25519MLKEM768
```

判断时请重点关注密钥交换组：

- `Negotiated TLS1.3 group: X25519MLKEM768`：表示本次 TLS 1.3 握手实际协商了混合后量子密钥交换。
- `Peer Temp Key: X25519`、`prime256v1` 等：表示本次连接仍使用传统密钥交换组，尚未使用混合 PQC。
- `Verification: OK` 或完整输出中的 `Verify return code: 0 (ok)`：仅表示服务端证书验证通过，不能证明使用了后量子密钥交换。
- `Ciphersuite`（例如 `TLS_AES_256_GCM_SHA384`）表示 TLS 对称加密套件，也不能单独用于判断是否启用了 PQC。

如需进行严格能力检查，可额外将客户端限制为只提供混合组：

```shell
openssl s_client \
  -connect "${HOST}:${PORT}" \
  -servername "${HOST}" \
  -tls1_3 \
  -groups X25519MLKEM768 \
  -CAfile "${CA_FILE}" \
  -verify_hostname "${HOST}" \
  -verify_return_error \
  -brief </dev/null 2>&1
```

当 GROUP=X25519MLKEM768 且部署尚未升级时，该检查预期无法完成握手；部署升级后，成功握手并显示 `Negotiated TLS1.3 group: X25519MLKEM768` 才是正向验证结果。单独的握手失败也可能由证书、SNI、网络或端点配置问题引起，应结合前面的兼容模式结果排查。

### 4. 分批验证与上线

建议先在测试环境验证 TLS 握手延迟、CPU 与内存开销、弱网环境、网关和防火墙对较大 ClientHello 的处理，再测试设备批量重连和发布订阅。对长连接而言，额外成本主要集中在握手阶段，但实际影响需要结合设备与负载测量。

## 常见问题

1. **TLS 1.3 是否就等于后量子加密？**

不等于。必须实际协商后量子密钥交换组。传统 X25519 的 TLS 1.3 连接仍不是混合 PQC 连接。

2. **旧客户端是否会受到影响？**

允许传统 TLS 密钥交换时，旧客户端可以继续连接，但其连接不具备混合 PQC 保护；如果客户强制 PQC，则不兼容客户端将无法连接。

3. **需要重新申请证书吗？**

本次能力仅涉及密钥交换，通常不需要。后量子证书与签名体系是独立的演进方向。

4. **历史连接会自动受到保护吗？**

不会。升级只能保护采用新算法建立的连接，无法追溯保护已被记录的历史流量。现有长连接也需要建立新的、实际协商混合组的 TLS 会话才能获得相应保护。

5. **现在已经可以使用了吗？**

EMQX Cloud 可以通过升级客户现有部署的服务端组件启用混合后量子 TLS 1.3。所有现有部署版本均可通过升级服务端组件启用。客户需要确保客户端 TLS 实现支持 X25519MLKEM768，并联系 EMQX Cloud 技术支持团队申请评估和安排升级。

## 面向未来的 MQTT 安全基础设施

后量子安全不是一次性的证书或算法替换，而是跨越设备、网络与云平台的长期技术演进。EMQX Cloud 希望通过托管式基础设施升级，让客户无需重构 MQTT 应用即可逐步采用新一代传输安全能力。

如果您的项目涉及长生命周期设备、敏感工业数据或有明确的后量子安全要求，请通过工单联系我们。EMQX Cloud 团队将协助确认客户端兼容性，并为现有部署安排服务端升级。

**参考资料：**

- [NIST FIPS 203 — ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
- [OpenSSL 3.5 — TLS configuration and supported groups](https://docs.openssl.org/3.5/man3/SSL_CONF_cmd/)
- [Go 1.24 release notes](https://go.dev/doc/go1.24)
- [EMQX Cloud — MQTT 部署连接指南](https://docs.emqx.com/zh/cloud/latest/connect_to_deployments/deploy_mqtt_broker.html)

<section class="promotion">
    <div>
        咨询 EMQ 技术专家
    </div>
    <a href="https://www.emqx.com/zh/contact?product=solutions" class="button is-gradient">联系我们 →</a>
</section>
