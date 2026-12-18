Quantum computing is driving a transition in the foundations of cryptographic infrastructure. For IoT, devices deployed today may remain in service for more than a decade, while the industrial telemetry, vehicle data, and business information they transmit may remain sensitive for years.

Protecting this data without disrupting existing devices and business operations is an important challenge for the next generation of MQTT cloud services.

To help address this challenge, EMQX Cloud provides **hybrid post-quantum TLS 1.3** for customers with requirements, combining conventional and post-quantum cryptographic mechanisms to strengthen the security of MQTT connections against future quantum computing threats.

## Why IoT Needs to Prepare for Post-Quantum Security

RSA and elliptic-curve cryptography underpin much of today's public-key infrastructure. However, a sufficiently capable fault-tolerant quantum computer could undermine these mechanisms.

One particularly important threat is Harvest Now, Decrypt Later (HNDL). An attacker could collect and store encrypted communications today, then attempt to decrypt them once quantum computing capabilities become sufficiently advanced.

Even conventional ECDHE-based forward secrecy does not eliminate this future threat to recorded key exchanges. This makes early preparation especially important for industrial IoT, connected vehicles, energy infrastructure, and other applications involving long-lived devices or data that must remain confidential over extended periods.

## Post-Quantum Cryptography Is Moving into Practice

In August 2024, the National Institute of Standards and Technology ([NIST](https://www.nist.gov/)) published [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), standardizing the Module-Lattice-Based Key-Encapsulation Mechanism (ML-KEM). As cloud providers, networking infrastructure, and the security industry accelerate their post-quantum cryptography (PQC) migration efforts, PQC is moving beyond research and into practical deployment.

In response to this transition, EMQX Cloud enables hybrid post-quantum TLS for existing deployments through a server-side upgrade, based on customer requirements.

## How EMQX Cloud Supports Post-Quantum Encryption

### Hybrid Post-Quantum TLS 1.3

EMQX Cloud's hybrid key exchange uses X25519MLKEM768, combining conventional X25519 elliptic-curve key agreement with NIST-standardized ML-KEM-768. Under the assumptions of a sound hybrid construction and implementation, the combined exchange retains protection if at least one component remains secure.

The expected communication path is:

`MQTT client / IoT device → TLS 1.3 (X25519MLKEM768) → EMQX Cloud MQTT TLS endpoint`

The hybrid exchange occurs during the TLS handshake. Subsequent MQTT messages continue to travel through a symmetrically encrypted TLS channel. The upgrade does not require changes to MQTT 3.1.1, MQTT 5.0, topics, QoS, publish/subscribe semantics, or existing MQTT authentication mechanisms

EMQX Cloud can enable X25519MLKEM768 by upgrading the server-side components of existing deployments, across deployment versions. Customers need a client-side TLS implementation that supports TLS 1.3 and X25519MLKEM768, and must configure the client to offer or prefer this hybrid group. Clients without this capability may continue to use conventional key exchange where permitted by the deployment's TLS policy, but those connections will not receive hybrid post-quantum key exchange protection.

### Understanding the Boundary Between Key Exchange and Authentication

Hybrid key exchange addresses transport confidentiality. It does not make existing RSA or ECDSA certificates quantum-resistant for authentication. ML-DSA, certificate trust, and mutual TLS (mTLS) are separate areas of digital-signature and authentication migration; they are outside the hybrid key exchange capability described in this article.

The hybrid key exchange described here protects transport confidentiality between the MQTT client and the cloud TLS termination point. It is not application-layer end-to-end encryption between MQTT publishers and subscribers, nor does it imply PQC protection for every console, data integration, storage, or internal service connection.

## How to Prepare Your EMQX Cloud Deployment

Customers can request this capability by contacting EMQX Cloud support team. We will review the deployment, check client compatibility, and arrange a server-side upgrade.

The capability can be enabled across all existing deployment versions through a server-side component upgrade. No migration to a specific EMQX Cloud version is required.

Before enabling hybrid post-quantum TLS, verify that the TLS implementation used by your MQTT client supports X25519MLKEM768.

### 1. Check Client-Side TLS Capabilities

| Client environment | Recommended action |
| --- | --- |
| OpenSSL-based applications (C/C++, some Python runtimes) | Use a maintained, security-patched OpenSSL 3.5 or newer compatible release. Verify the library actually loaded by the application and its available key exchange groups. |
| Go MQTT clients | Go 1.24 introduced default X25519MLKEM768 support. Use a maintained Go version in production and ensure TLS settings do not disable the hybrid group. |
| Java, Node.js, mobile and embedded clients | Check whether the actual TLS provider, SDK, or device firmware supports TLS 1.3 and X25519MLKEM768; the MQTT SDK version alone is insufficient. |
| Legacy devices | No immediate hardware replacement is expected. Continue using compatible conventional TLS where permitted by the deployment policy, and plan firmware upgrades. |

For devices that cannot implement PQC, a compatible edge gateway may be an option. This protects the gateway-to-cloud connection only; device-to-gateway communication must be secured independently.

### 2. Keep the Existing MQTT Connection Workflow

After the server-side upgrade, continue using the full broker hostname, TLS port, trusted CA certificate, and existing MQTT credentials shown or configured in the deployment console.

- **Serverless:** The MQTT TLS port is 8883.
- **Dedicated Flex and BYOC:** Use the TLS endpoint and port configured for the deployment.

Enabling hybrid key exchange normally requires no changes to MQTT topics, application logic, or username/password authentication, and does not require replacing existing RSA/ECDSA server certificates solely for this purpose. Keep CA and hostname verification enabled, and configure the correct SNI.

The important requirement is that the client supports and actually negotiates X25519MLKEM768; TLS 1.3 support alone does not mean that a connection is using post-quantum key exchange. Configure the supported group in the TLS library used by your client.

### 3. Compare TLS Key Exchange Before and After the Upgrade

Run the command below to capture a baseline for the current TLS connection.

After contacting EMQX Cloud support team and completing the server-side upgrade, run the exact same command from the same client and network path against the same hostname and port. Comparing the negotiated key exchange group shows whether the connection is using the hybrid post-quantum algorithm.

**Client requirement:** Use OpenSSL 3.5 or later, which introduced ML-KEM and X25519MLKEM768 support. The default system OpenSSL on Ubuntu 24.04 is from the 3.0 series and cannot be used to verify this hybrid group. Use a separate OpenSSL 3.5+ test environment or container; do not replace the system OpenSSL just for this test.

First, check the client version and confirm that the target group is available:

```shell
openssl version
openssl list -tls1_3 -tls-groups | grep -i MLKEM
```

Run and save the full output before the upgrade. After the feature is enabled, run the exact same command against the same endpoint:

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

Replace the hostname, port, and CA file with the actual deployment connection details. Dedicated Flex and BYOC customers should use their configured TLS port; Serverless commonly uses port 8883.

**Before the upgrade (using GROUP=X25519):**

if certificate verification and the TLS handshake succeed, the output will normally show a conventional key exchange, for example:

```
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Verification: OK
Peer Temp Key: X25519, 253 bits
```

**After the upgrade (using GROUP=X25519MLKEM768):**

The expected output is:

```
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Verification: OK
Negotiated TLS1.3 group: X25519MLKEM768
```

Pay particular attention to the negotiated key exchange group:

- `Negotiated TLS1.3 group: X25519MLKEM768` means this TLS 1.3 handshake actually negotiated the hybrid post-quantum key exchange.
- `Peer Temp Key: X25519`, `prime256v1`, or another conventional group means this connection still uses a classical key exchange and is not using hybrid PQC.
- `Verification: OK` or `Verify return code: 0 (ok)` in the full output only confirms that the server certificate was verified. It does not prove that post-quantum key exchange was used.
- `Ciphersuite` (for example, `TLS_AES_256_GCM_SHA384`) identifies the TLS symmetric cipher suite and cannot by itself establish PQC support.

For a strict capability check, you can additionally restrict the client to offer only the hybrid group:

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

Before the deployment upgrade, a handshake restricted to X25519MLKEM768 is expected to fail. After the upgrade and client configuration, a successful handshake showing `Negotiated TLS1.3 group: X25519MLKEM768` is positive evidence of support. A handshake failure alone may also be caused by certificate, SNI, network, or endpoint configuration issues, so interpret it together with the compatibility-mode result above.

### 4. Validate and Roll Out Incrementally

Start in a test environment. Measure handshake latency, CPU and memory use, behavior on constrained networks, and how gateways or firewalls handle larger ClientHello messages.

Test large-scale device reconnection and publish/subscribe workflows before expanding deployment.

For persistent MQTT connections, additional cost is concentrated primarily in connection establishment, but its actual impact should be measured with representative workloads.

## Frequently Asked Questions

1. **Does TLS 1.3 automatically provide post-quantum security?**

No. A compatible post-quantum key exchange group must actually be negotiated. TLS 1.3 using conventional X25519 alone does not provide hybrid PQC protection.

2. **Will older clients still connect?**

If conventional TLS key exchange is allowed, older clients can continue to connect without hybrid PQC protection. A strict PQC-only configuration will reject incompatible clients.

3. **Do I need a new certificate?**

Generally, no. Enabling hybrid post-quantum key exchange does not require replacing existing TLS certificates. Post-quantum certificates and digital signatures are a separate migration.

4. **Does the upgrade protect historical traffic or existing connections?**

No. Traffic recorded before adoption is not retroactively protected. Existing connections must establish a new TLS session that actually negotiates the hybrid group.

5. **Is the feature available today?**

Yes. EMQX Cloud can enable hybrid post-quantum TLS 1.3 by upgrading the server-side components of existing deployments. All existing deployment versions can be supported through a server-side upgrade.

Customers must ensure that their client-side TLS implementation supports X25519MLKEM768 and contact EMQX Cloud Support to request an assessment and arrange the upgrade.

## Building MQTT infrastructure for the Post-Quantum Era

Post-quantum security is a long-term transition spanning devices, networks, and cloud platforms, not a one-time algorithm or certificate replacement. Through managed infrastructure upgrades, EMQX Cloud aims to make next-generation transport protection accessible without requiring customers to redesign MQTT applications.

If your project involves long-lived devices, sensitive industrial data, or explicit post-quantum security requirements, contact us through a support ticket. Our team can help assess client compatibility and arrange the necessary server-side upgrade for your existing deployment.

## References

- [NIST FIPS 203 — ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
- [OpenSSL 3.5 — TLS configuration and supported groups](https://docs.openssl.org/3.5/man3/SSL_CONF_cmd/)
- [Go 1.24 release notes](https://go.dev/doc/go1.24)
- [EMQX Cloud — Connect to a deployment](https://docs.emqx.com/en/cloud/latest/connect_to_deployments/deploy_mqtt_broker.html)

<section class="promotion">
    <div>
        Talk to an Expert
    </div>
    <a href="https://www.emqx.com/en/contact?product=solutions" class="button is-gradient">Contact Us →</a>
</section>
