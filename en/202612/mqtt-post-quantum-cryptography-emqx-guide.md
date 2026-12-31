## Introduction

IoT devices are built to stay in service for years, often decades. Smart meters, connected vehicles, and industrial gateways deployed today may still be transmitting data well into the 2030s. This creates a long-term security challenge: data encrypted today could be recorded and decrypted in the future as quantum computing advances. Known as *Harvest Now, Decrypt Later*, this risk makes the transition to post-quantum cryptography (PQC) an increasingly important consideration for IoT infrastructure.

For MQTT deployments, preparing for this transition involves more than replacing one cryptographic algorithm with another. TLS relies on public-key cryptography for both key exchange and authentication, and these two mechanisms present different migration challenges. While hybrid post-quantum key exchange can be introduced without replacing existing certificates, migrating digital signatures requires changes across certificate authorities, device identities, and often the broader device trust infrastructure.

EMQX supports hybrid post-quantum key exchange with X25519MLKEM768 from version 6.2, alongside ML-DSA certificate support in version 6.3.3. These capabilities provide a path for MQTT deployments to begin adopting PQC while managing compatibility and operational costs across heterogeneous device fleets.

This guide explains how to verify PQC support in EMQX, configure clients to negotiate hybrid key exchange, migrate certificate authentication, assess the impact on handshake overhead, and plan a gradual transition.

## Why MQTT Fleets Should Start PQC Transition Now

Recent developments have brought greater urgency to the PQC transition.

On 2 December, the US National Security Agency [advised](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) owners, operators and vendors of national security systems to "immediately accelerate" the transition to post-quantum cryptography. A [joint statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) from the Office of the National Cyber Director, NSA and CISA gave the reason: AI companies had disclosed discoveries that "impact the security of some cryptography currently in use". The same statement says that these advances "do not present an immediate and widespread threat to that cryptography", and Anthropic and OpenAI [said](https://www.anthropic.com/news/joint-statement-cryptography) on 5 December that the findings do not affect the NIST post-quantum standards.

Google and Microsoft then set a date, 15 March 2027, for [Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/) and [Edge](https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/) to stop trusting certificate authority keys that use ECDSA P-256. Both recommend turning on `X25519MLKEM768` now. If browser clients reach your broker over WebSocket, check whether the certificate on that endpoint chains to a P-256 CA key.

## Two Migrations with Different Lead Times

[TLS](https://www.emqx.com/en/blog/fortifying-mqtt-communication-security-with-ssl-tls) uses public-key cryptography twice, and the two uses can be migrated separately.

### Key Exchange

Key exchange establishes the session secret. It is the part exposed to recorded traffic, and it is the easier part to change. `X25519MLKEM768` combines classical X25519 with ML-KEM-768 ([FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)) and is specified for TLS 1.3 in [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html). A hybrid group stays secure as long as at least one of its two components does, so the session key holds if either X25519 or ML-KEM-768 is later broken. Turning it on needs no new certificates: `broker.emqx.io` negotiates the hybrid group while presenting an ordinary RSA certificate chain.

### Authentication

Authentication uses digital signatures, in the certificates and in the handshake itself. A forged signature is only useful while the certificate is still trusted, so recorded traffic is not exposed in the same way. This migration takes longer, because it involves your certificate authority, every device certificate, and often firmware signing and hardware roots of trust. A 6.3.3 listener can present an ML-DSA-65 certificate chain ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)) and verify ML-DSA-65 client certificates, covered below.

## Check What Your Broker Can Negotiate

EMQX 6.2 and later can negotiate the post-quantum hybrid key exchange group `X25519MLKEM768` on its TLS listeners. The official `emqx/emqx-enterprise:6.3.3` image does it without any listener configuration, and a listener can also present an ML-DSA certificate chain.

Our public broker, `broker.emqx.io`, negotiates the hybrid group. You can see it with one command and OpenSSL 3.5 or later:

```shell
openssl s_client -connect broker.emqx.io:8883 -servername broker.emqx.io \
  -verify_hostname broker.emqx.io -verify_return_error \
  -tls1_3 -groups X25519MLKEM768 -brief -no_ign_eof </dev/null
```

The output includes these lines:

```
Protocol version: TLSv1.3
Verification: OK
Negotiated TLS1.3 group: X25519MLKEM768
```

That command offers the hybrid group and nothing else. A client with default settings gets classical X25519 from the same broker.

To check your own EMQX deployment, run this on each EMQX node that accepts MQTT over TLS:

```shell
emqx eval 'lists:member(x25519mlkem768, ssl:groups(default)).'
```

A result of `true` means the node can negotiate the hybrid group. Two conditions determine whether the check returns `true`:

- **EMQX version:** EMQX 6.2.0 or later, or 6.1.2 or later in the 6.1 series.
- **Package build:** The package has to be built against OpenSSL 3.5 or later. For EMQX 6.3.3, that is the Docker image and the packages for Debian 13, EL10 and Amazon Linux 2023; Packages for earlier distribution releases, including EL9, Debian 12 and Ubuntu 24.04, return `false`, and a newer OpenSSL on the host does not change that. ML-DSA certificates have the same package requirement.

If the check returns `false`, run the official Docker image or terminate TLS at a load balancer that supports the group. Then repeat the `openssl s_client` command from the top of this post with your own hostname and port. For a private CA, add `-CAfile` with the path to your CA certificate.

## Make Sure Clients End Up on the Hybrid Group

A `true` from the node check does not mean your clients use the hybrid group. When a client sends key shares for both `X25519MLKEM768` and `X25519`, the EMQX 6.3.3 listener selects classical `X25519`, even if the client lists the hybrid group first. OpenSSL 3.5 sends both by default, and so do clients built on it, such as Node.js 22.20 and later. EMQX 6.3.3 has no listener option for key exchange groups, so the client's offer decides the outcome.

Three client settings cover the cases:

| Client offer | OpenSSL `-groups` or MQTT.js `ecdhCurve` | Key shares sent | Negotiated group |
| --- | --- | --- | --- |
| Library defaults | not set | hybrid and X25519 | `X25519` |
| Hybrid only | `X25519MLKEM768` | hybrid | `X25519MLKEM768` |
| Hybrid first, classical second | `X25519MLKEM768:X25519` | hybrid | `X25519MLKEM768` |

The hybrid-only setting requires the group. Against a broker without it, the handshake fails. The third setting sends a key share for the hybrid group only and lists X25519 as a second choice, so a server without the hybrid group asks the client to retry and the connection completes on X25519 after one extra round trip. Use that form while you roll out, and the strict form for data that must not travel under a classical key exchange.

In MQTT.js, both are connection options:

```javascript
import mqtt from 'mqtt'
import { randomBytes } from 'crypto'

// broker.emqx.io gives each username its own topic space. Use this
// username in every client that should exchange messages with this one.
const username = `emqx-${randomBytes(8).toString('hex')}`
console.log(`Username: ${username}`)

const client = await mqtt.connectAsync('mqtts://broker.emqx.io:8883', {
  username,
  minVersion: 'TLSv1.3',
  ecdhCurve: 'X25519MLKEM768' // 'X25519MLKEM768:X25519' during rollout
})
console.log('connected with', client.stream.getProtocol())
await client.endAsync()
```

Node.js has to bundle OpenSSL 3.5 or later, which in the 22 line means 22.20 or later. Check with `node -p process.versions.openssl`.

On devices, support depends on the embedded TLS stack. [wolfSSL 5.8.0](https://www.wolfssl.com/hybrid-post-quantum-key-exchange-in-wolfssl-5-8-0/) lists X25519 with ML-KEM-768 among its TLS 1.3 hybrid groups. For ESP32 with Mbed TLS, Espressif's [esp-pqc component](https://developer.espressif.com/blog/2026/10/esp32-post-quantum-cryptography/) adds `X25519MLKEM768` and ML-DSA-65 certificates. Espressif describes it as designed for evaluation and benchmarking, and notes that applications have to configure larger TLS I/O buffers.

A load balancer that terminates TLS can decide for the whole fleet, including browsers and other clients whose TLS settings you cannot change. In an NGINX build with OpenSSL 3.5 or later, set these directives in the `stream` server that listens on port 8883, replacing its existing `ssl_protocols` directive:

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ecdh_curve X25519MLKEM768:X25519;
```

With these settings, NGINX selects the hybrid group for every TLS 1.3 client that offers it, library defaults included. Clients that offer only X25519, and TLS 1.2 clients, still connect. To see what the fleet negotiates, add `$ssl_protocol` and `$ssl_curve` to the stream `log_format`. When the log shows only `X25519MLKEM768`, set `ssl_protocols TLSv1.3` and shorten the list to `X25519MLKEM768`. From then on, clients that offer only classical groups cannot complete the handshake with that endpoint.

These settings protect the connection from the client to NGINX. The connection from NGINX to EMQX needs its own TLS configuration if that link also requires protection. With mutual TLS, NGINX also becomes the place where client certificates are verified.

## Inspect the Chain You Present Today

Before planning ML-DSA, look at the chain your clients receive. With OpenSSL 3.5 or later, and `-CAfile` added for a private CA:

```shell
broker_host=mqtt.example.com
openssl s_client -connect "${broker_host}:8883" -servername "$broker_host" \
  -verify_hostname "$broker_host" -verify_return_error </dev/null
```

Under `Certificate chain`, each entry has a line with the subject's public key algorithm (`PKEY`) and the algorithm the issuer used to sign the certificate (`sigalg`). An entry in a classical chain looks like this:

```
a:PKEY: RSA, 2048 (bit); sigalg: sha256WithRSAEncryption
```

An entry in an ML-DSA chain looks like this:

```
a:PKEY: ML-DSA-65, 15616 (bit); sigalg: ML-DSA-65
```

A post-quantum authentication path needs ML-DSA public keys from the leaf through the trusted root, and ML-DSA issuer signatures on the leaf and every intermediate. A leaf with an ML-DSA key that was signed by an ECDSA issuer still depends on ECDSA. The root is usually not part of this output, so check its key in the trust store your clients use. If a load balancer terminates TLS, clients see the load balancer's chain, so inspect the hostname and port your clients use.

## What an ML-DSA Listener Changes

An ML-DSA certificate changes who can connect. Every client of a listener that presents only an ML-DSA-65 chain must support TLS 1.3 and be able to verify ML-DSA-65 signatures. A TLS 1.3 client that offers only ECDSA and RSA signature algorithms is rejected during the handshake. For a mixed fleet, keep the existing RSA or ECDSA listener and deploy the ML-DSA certificate on a separate listener. Clients can negotiate `X25519MLKEM768` on both.

Client certificates are a separate decision. If you also move client authentication to ML-DSA, each device needs its own ML-DSA-65 certificate and sends its chain and signature in the handshake, which adds a similar number of bytes in the other direction.

## What It Costs on the Wire

Post-quantum keys and signatures are larger, and MQTT devices are often on links where bytes matter. The table shows full TLS 1.3 handshakes between an OpenSSL 3.5 client and EMQX 6.3.3, with server authentication only. The listener sends a leaf certificate and one intermediate. The figures are handshake message bytes, without record and TCP/IP overhead, and the ECDSA rows vary by a byte or two with the signature encoding.

| Server certificate chain | Key exchange | Client to broker | Broker to client | Total |
| --- | --- | --- | --- | --- |
| ECDSA P-256 | X25519 | 282 | 1,218 | 1,500 |
| ECDSA P-256 | X25519MLKEM768 | 1,458 | 2,306 | 3,764 |
| ECDSA P-384 | X25519 | 282 | 1,371 | 1,653 |
| ECDSA P-384 | X25519MLKEM768 | 1,458 | 2,458 | 3,916 |
| RSA-2048 | X25519 | 282 | 2,194 | 2,476 |
| RSA-2048 | X25519MLKEM768 | 1,458 | 3,282 | 4,740 |
| ML-DSA-65 | X25519 | 282 | 14,705 | 14,987 |
| ML-DSA-65 | X25519MLKEM768 | 1,458 | 15,793 | 17,251 |

Hybrid key exchange adds about 2.3 kB to a full handshake, whatever the certificates: the client's key share grows from 32 to 1,216 bytes and the broker's from 32 to 1,120. Moving from a P-256 chain to P-384 adds about 150 bytes. An all-ML-DSA-65 chain adds much more. The Certificate message grows from about 960 bytes with ECDSA P-256 to 11,208, and the CertificateVerify message from about 80 to 3,317.

How much this matters depends on how often a device connects. MQTT connections are long-lived, and a device that stays connected for days pays the cost once. A battery-powered sensor that connects, publishes and disconnects every 15 minutes performs 96 handshakes a day. With an ECDSA P-256 chain and X25519, that is about 144 kB of handshake data a day. Hybrid key exchange adds about 220 kB. An ML-DSA-65 chain with the hybrid group brings the total to about 1.7 MB a day. On a metered cellular or satellite link, budget for that before you roll out.

Session resumption takes the certificates out of a reconnect, which is where most of that cost sits. EMQX supports [TLS 1.3 session tickets](https://docs.emqx.com/en/emqx/latest/guides/network/emqx-mqtt-tls.html).

They need two settings:

- `ssl_options.session_tickets` on the listener;
- `node.tls_stateless_tickets_seed` on the node.

Without the seed, the broker issues no tickets. After each handshake the broker sends a ticket, and the client presents it on its next connection. With the hybrid group negotiated every time, the sizes are:

| Authentication | `session_tickets` | Full handshake | Resumed handshake | New ticket |
| --- | --- | --- | --- | --- |
| Server only, ECDSA P-256 chain | `stateless` | 3,764 | 2,910 | 148 |
| Server only, ML-DSA-65 chain | `stateless` | 17,251 | 2,910 | 148 |
| Mutual, ECDSA P-256 on both sides | `stateless_with_cert` | 4,980 | 3,374 | 612 |
| Mutual, ML-DSA-65 on both sides | `stateless_with_cert` | 31,959 | 8,500 | 5,738 |

In `stateless` mode the broker has no client certificate information after resumption, so deployments that authenticate or authorize by client certificate need `stateless_with_cert`. Its ticket grows with the device certificate, and the client sends the ticket back inside the resumed handshake. With ML-DSA-65 device certificates a reconnect still costs about 14 kB, ticket included, which is less than half of the full handshake.

The larger chain also affects round trips. The broker's first flight with an ML-DSA-65 chain is 14.7 kB with X25519 and 15.8 kB with the hybrid group. Both exceed the ten-segment initial congestion window of [RFC 6928](https://www.rfc-editor.org/rfc/rfc6928.html) (about 14.6 kB at a 1,460-byte segment size), so the broker has to wait for an acknowledgement before it sends the rest, which adds a round trip to the handshake.

## Parameter Sets and Policy

`X25519MLKEM768` is the group that RFC 10024 registers as recommended, and it is where most deployments should start. Some policies set dates or ask for more.

US federal agencies work to fixed dates. Under [Executive Order 14412](https://www.federalregister.gov/d/2026-12909) of June 2026 they must move their High Value Assets and high impact systems, other than national security systems, to post-quantum key establishment by 31 December 2030 and to post-quantum digital signatures by 31 December 2031. [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) identifies the quantum-vulnerable standards and what replaces them.

National security systems follow CNSA 2.0, the NSA's Commercial National Security Algorithm Suite. It specifies ML-KEM-1024 for key establishment and ML-DSA-87 for signatures, so the examples in this post fall outside it. The requirements are in the FAQ linked from the [NSA CNSA Suite page](https://www.nsa.gov/Resources/CNSA-Suite/). If your policy calls for the larger parameter set, or for P-384 as the classical component, EMQX 6.3.3 also negotiates `SecP384r1MLKEM1024` and `MLKEM1024` when the client offers only that group.

## Beyond TLS: End-to-End Message Protection

Post-quantum TLS protects data in transit between a client and the TLS termination point. However, when a broker or gateway terminates TLS, it can still access the MQTT payload. Protecting the transport channel does not, by itself, provide end-to-end message confidentiality.

This is where end-to-end message protection becomes important. The newly formed [OASIS Messaging Security Subcommittee](https://groups.oasis-open.org/communities/community-home?CommunityKey=f9a99df6-655c-4872-9e64-018dcae60008), bringing together participants from the MQTT and AMQP communities, has made end-to-end message protection its first focus. EMQ participates in the OASIS MQTT Technical Committee, which hosts the subcommittee.

Post-quantum TLS and end-to-end message protection address different parts of the security model. For deployments where brokers or gateways should not have access to plaintext payloads, message-level protection is an additional consideration beyond securing the TLS connection.

## A Rollout Order

1. **Inventory your TLS infrastructure.** Identify where TLS terminates for MQTT (EMQX listeners and load balancers), which TLS library and version each device type runs, and which certificate chain each endpoint presents.
2. **Verify PQC support.** Run the node check and the handshake check on every endpoint.
3. **Enable hybrid key exchange gradually.** Configure clients with the fallback form, or prefer it at the load balancer, and measure handshake success and latency on real devices and links.
4. **Enforce hybrid key exchange where required.** Require the hybrid group where the data calls for it, with the strict client setting or at the load balancer.
5. **Plan ML-DSA as a separate migration project.** Plan a CA that issues ML-DSA chains, a separate listener, reissued device certificates, and session tickets where devices reconnect often.

For detailed configuration instructions, including the node check, handshake verification, MQTT.js, NGINX, certificate chain inspection, mutual TLS, and ML-DSA handshake signature verification, see the [Post-Quantum Cryptography Guide](https://docs.emqx.com/en/emqx/latest/guides/network/post-quantum-cryptography.html) in the EMQX documentation.

<section class="promotion">
    <div>
        Talk to an Expert
    </div>
    <a href="https://www.emqx.com/en/contact?product=solutions" class="button is-gradient">Contact Us →</a>
</section>
