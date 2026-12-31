When millions of devices connect to an MQTT broker over TLS, the broker has two distinct jobs. It has to handle bursts of TLS handshakes as devices come online, then encrypt and decrypt messages for as long as those connections stay open. Over the past few years, we’ve worked to reduce the CPU cost of both.

In a benchmark we ran on Amazon EC2, **four EMQX nodes sustained 2 million concurrent MQTT connections over TLS**, averaging 500,000 connections per node. The cluster received 50,000 QoS 1 messages per second and delivered 50,000 per second to subscribers.

Under the same workload, switching from Intel Xeon–based Amazon EC2 C8i instances to Amazon EC2 C9g instances powered by AWS Graviton5 **cut average CPU utilization by 59.4%, from 29.89% to 12.15%**.

## Why Test with Four Nodes?

We chose four nodes to leave room for failover across Availability Zones (AZs). Consider a deployment with two nodes in each of two AZs. Under normal conditions, each zone handles 1 million connections.

If one zone goes offline, the affected devices reconnect to the other zone. At a design capacity of 1 million connections per node, the two remaining nodes have room for all 2 million connections.

That’s where the CPU cost of establishing connections matters most. The surviving nodes have to keep forwarding messages for connected devices while negotiating TLS sessions with a wave of returning clients.

## Benchmarking EMQX on Amazon EC2

We ran EMQX 6.3.3 on four Amazon EC2 instance types. Each run used four nodes, each with 32 vCPUs and 64 GiB of memory. EMQX terminated TLS directly and authenticated clients using JSON Web Tokens (JWTs).

We measured CPU utilization in two phases.

- **Connection ramp-up.** Clients established 2,000 new TLS connections per second. Each connection required a TLS handshake and key negotiation on top of the TCP handshake. At that rate, the cryptographic work adds up quickly.
- **Steady-state messaging.** With all 2 million connections open, the cluster received 50,000 messages per second from publishers and delivered 50,000 messages per second to subscribers. Both sides used MQTT QoS 1. Compared with QoS 0, the broker has extra work to do. It must acknowledge incoming messages and track outgoing messages until subscribers acknowledge them.

| Amazon EC2 instance | Processor | Peak CPU during ramp-up | Average CPU at steady state |
| --- | --- | --- | --- |
| C8i | Intel Xeon | 38.17% | 29.89% |
| C7g | AWS Graviton3 | 28.77% | 26.54% |
| C8g | AWS Graviton4 | 26.42% | 21.16% |
| **C9g** | **AWS Graviton5** | **15.47%** | **12.15%** |

Compared with C8i, **C9g reduced peak CPU utilization during ramp-up by 59.5% and average CPU utilization at steady state by 59.4%**. During the 20-minute steady-state observation window, our monitoring recorded no client disconnects or dropped messages.

## Why AWS Graviton Performs Well with EMQX

To understand the results, we started with a question about the hardware. How many physical cores sit behind those 32 vCPUs?

EMQX runs on Erlang/OTP. A lightweight Erlang process manages each MQTT connection. When many devices publish at once, multiple scheduler threads in the Erlang virtual machine run these processes in parallel.

By default, a `c8i.8xlarge` instance provides 32 vCPUs across 16 physical cores. The two hardware threads on each core share some execution resources. A `c9g.8xlarge` instance provides **32 physical cores, one per vCPU**, so more Erlang schedulers can run on separate cores at the same time.

As more teams deploy EMQX on Graviton, we’ve continued to optimize Erlang/OTP process scheduling and TLS termination to make better use of that parallelism.

Core count tells only part of the story. The C8g and C9g instances we tested both have 32 physical cores, yet **C9g used 42.6% less CPU on average than C8g** under the same steady-state workload.

## Optimizing AWS Instance Selection for Two-AZ Deployments

Based on these results, we recommend AWS Graviton as the first choice for new EMQX deployments on AWS. At public Linux On-Demand rates in the US East (N. Virginia) Region, moving from C8i to the same size C9g would also **reduce Amazon EC2 instance costs by about 7.2%**.

For a two-AZ deployment, we size the cluster for the moment one zone goes offline. In our four-node example, the average connection count on each surviving node would double from 500,000 to 1 million. Each node needs enough memory for those connections and enough CPU to handle the burst of TLS handshakes.

- **For Intel C8i clusters, we recommend keeping the compute-optimized C series.** Average CPU utilization was already close to 30% at steady state. We’d retain that compute capacity to handle the additional message traffic and reconnects during failover.
- **For clusters running on Amazon EC2 C8g and C9g instances, we recommend evaluating M8g and M9g, respectively.** Moving from a compute-optimized `8xlarge` to a general-purpose `4xlarge` of the same generation preserves 64 GiB of memory per node while reducing the vCPU count from 32 to 16. At the same public rates and node count, **either move could lower Amazon EC2 instance costs by about 44%**.

The deciding factor is how much CPU the surviving nodes need when devices reconnect. If they can handle that burst while maintaining message delivery, the M series offers a way to retain the same memory per node at a lower cost.

## Conclusion

Running EMQX on AWS Graviton is more than a way to reduce CPU utilization. It gives teams more room to handle large-scale MQTT workloads, manage connection surges during failover, and make better use of their infrastructure resources.

By combining Graviton’s hardware capabilities with ongoing optimizations in EMQX and Erlang/OTP, we continue to improve the efficiency of large-scale MQTT deployments. For teams running EMQX on AWS, Graviton is a strong option to consider when planning new deployments or optimizing existing infrastructure.

<section class="promotion">
    <div>
        Talk to an Expert
    </div>
    <a href="https://www.emqx.com/en/contact?product=solutions" class="button is-gradient">Contact Us →</a>
</section>
