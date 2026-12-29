Traditional asset trees show how equipment is organized, but struggle to represent the complex, multidimensional relationships found in industrial environments. Physical connections, process flows, control dependencies, and fault propagation paths often intersect, forming the essential context for understanding production processes and analyzing equipment anomalies.

Device Agent brings these relationships together in a unified graph structure through equipment knowledge graphs. Combined with real-time streaming data and Graph RAG, this enables AI to identify critical correlations, filter out secondary noise, and more accurately trace faults back to their original sources, even during alarm storms and complex cascading failures. This improves root cause analysis and incident response while laying the foundation for scalable collaboration among industrial agents.

This article explores how to move beyond traditional asset trees built around hierarchical ownership and build Equipment Knowledge Graphs designed for industrial reasoning. This is more than a change in data modeling. It expands the contextual foundation of industrial AI from static equipment directories into a computable, traceable, and inferable network of relationships.

By bringing equipment entities, tags, processes, control logic, material flows, and failure modes into a unified graph model and linking them with real-time data, Device Agent provides industrial agents with the structured context needed for multi-hop relationship analysis and causal inference.

## The Semantic Bottleneck in Industrial AI Reasoning

As industrial enterprises adopt intelligent diagnostics and maintenance, they often rely on ISA-95-based hierarchies of enterprise, site, production line, unit, and equipment. These asset trees work well for asset inventory, access management, and monitoring groups, but were not designed for complex reasoning. Their structural limitations become apparent in industrial AI applications.

### Asset Trees Show Ownership, Not Real Process Relationships

Tree structures enforce a single parent-child hierarchy. A pump may belong to a production line or equipment unit, but its relationships with upstream tanks, downstream heat exchangers, valve assemblies, power circuits, control logic, and quality metrics are often multidimensional and interconnected.

- Material flows, energy flows, and electrical circuits frequently span multiple devices and process stages.
- Control dependencies are determined by PLCs, DCS systems, edge control logic, or recipe management systems, and do not necessarily follow the asset hierarchy.
- A single device may participate in multiple process stages, quality constraints, and fault propagation paths.

An asset tree can tell AI where a device belongs, but not how it affects other equipment.

### Missing Equipment Context Makes It Difficult to Narrow Down Fault Investigation

Industrial anomalies rarely occur in isolation. A stuck valve, for example, may cause flow deviations, increased pump vibration, reduced heat transfer efficiency, and temperature fluctuations, eventually triggering cascading alarms across multiple devices and systems.

The actual cause is often located upstream in the propagation chain. If AI only receives isolated alarms and hierarchical location information, it may focus on the most prominent, frequent, or latest anomalies rather than the original cause. Without multi-hop tracing across physical topologies and process dependencies, several problems arise:

- Secondary alarms may be mistaken for root causes, increasing false positives.
- Fault propagation paths are difficult to identify, slowing down troubleshooting.
- Alarm correlation relies on temporal proximity rather than causal relationships.

### Cross-System Data Silos Prevent Unified Semantic Understanding

Industrial data is distributed across ERP, MES, SCADA, time-series databases, equipment management systems, laboratory systems, and edge gateways.

These systems serve different business purposes and use different field names, coding conventions, object boundaries, and event semantics.

The same device, process, or fault may have different identifiers across systems. Even when data has been aligned, AI still struggles to understand the relationships among equipment, tags, processes, failure modes, and control logic without a unified semantic model.

Industrial AI therefore needs more than access to distributed data. It needs a structured contextual foundation that organizes equipment entities and their relationships.

## A PET Bottling Line Demo Powered by Device Agent

In a local demonstration environment, Device Agent models a PET bottling line that includes an air compressor, conveyor, filling machine, and packaging machine. These devices and their associated areas are connected in Neo4j, while MQTT delivers simulated device status and operating readings.

The demo illustrates how equipment knowledge graphs work together with real-time device data. AI can not only query the status of individual devices but also follow relationships such as material supply, compressed air supply, and area membership to identify equipment relevant to a particular issue.

The solution consists of three main components:

- **Neo4j:** Stores production line equipment, areas, device agents, and the business relationships between them.
- **Device Agent device service:** Receives device reports and provides the latest readings, including online status, speed, and instantaneous production output.
- **Agent Bot****:** Serves as user-facing interfaces, translating natural language questions into graph queries and presenting relationship graphs, device status, and textual explanations in a unified result card.

![Two troubleshooting paths](https://assets.emqx.com/images/6a354d949b1539cebc637b363c7b6bc9.png)

<center>Two troubleshooting paths</center>

When packaging output falls below expectations, operators may initially see that Packer 01 is online and still running. However, this only describes its current status and does not answer the question: Where should they investigate next?

If troubleshooting relies solely on the individual device page, the investigation may focus on the packaging machine itself while overlooking upstream material supply, conveyor operation, and compressed air conditions.

With Agent Bot, operators can ask questions about relationships across the production line:

> Packaging output is below expectations. Which device directly feeds Packer 01? Are there any compressed air or conveyor dependencies that should also be checked?

The workspace graph returns six nodes and eleven relationships. By following these relationships, operators can see that:

- Filler 01 directly supplies material to Packer 01.
- Filling Conveyor 01 feeds Filler 01.
- Air Compressor 01 supplies compressed air to Filler 01.
- All these devices are located in the Filling Zone and are shown as online in the graph.

![Agent Bot's production line query conversation. The green online status and the readings on the device cards come from the device service.](https://assets.emqx.com/images/ca65d36f0ae22a5efdacba261da280d9.png)

<center>Agent Bot's production line query conversation. The green online status and the readings on the device cards come from the device service.</center>

The key here is the direction of graph relationships. The relationship from Filler 01 to Packer 01 indicates that the former supplies material to the latter. Therefore, when investigating Packer 01's direct upstream equipment, the agent can traverse the supply relationship in reverse to identify Filler 01, then explore its associated compressed air and conveyor equipment.

The agent translates the natural language question into the corresponding graph query and organizes the results into an equipment relationship graph with a textual explanation.

This means AI provides more than isolated device readings: it offers a troubleshooting sequence grounded in actual equipment topology. Operators can first check the material feed between the filling and packaging machines, then inspect conveyor timing and compressed air supply to the filling section.

The graph does not replace trend analysis, alarm verification, or on-site inspection. Instead, it turns the question of where to start troubleshooting from an experience-based judgment into reusable relationship-based reasoning.

### Verify Current Equipment Status and Key Readings

When on-site personnel have already selected Packer 01, the current device will be used as context to explore its visible relationships.

After bringing the device online through the simulated connection on the page, personnel can ask:

> Which area does this device belong to, and which device agent is it associated with? Also, check its online status, speed, and instantaneous output.

The query scope follows the currently selected device. The relationship graph shows that Packer 01 belongs to the Filling Zone and is connected to the PET bottling line device agent.

At the time of the screenshot below, the device is online and running. Its reported speed is 118, and its instantaneous output is 116. On-site personnel can compare these readings against shift targets and historical trends to determine whether further checks on material feeding and packaging timing are needed.

![Current device query in the Device Agent. The screenshot keeps the device selection, conversation, graph, and status panels.](https://assets.emqx.com/images/67c21d2f9b3de44b500e624aa9c19e8d.png)

<center>Current device query in the Device Agent. The screenshot keeps the device selection, conversation, graph, and status panels.</center>

**The difference between Bot and agent (for device) lies in their query scope:**

- **Bot:** Explores relationships across multiple devices throughout the production line.
- **Agent (for device):** Focuses on a selected device or a specific device type to verify status, readings, and local relationships.

These two entry points allow users to investigate from either a production-wide perspective or the equipment currently being handled on site.

## Building Equipment Relationship Graphs with Neo4j

Before importing production line records into Neo4j, the graph model needs clearly defined boundaries:

- **Equipment entities:** Pumps, valves, compressors, heat exchangers, motors, PLCs, edge gateways, and other equipment.
- **Tags:** Temperature, pressure, flow, vibration, liquid level, and other measurement points.
- **Process, resource, and knowledge entities:** Process stages, production line units, materials, energy circuits, and failure modes.

These objects are then connected through relationships such as ownership, physical connections, process flows, control dependencies, measurement mappings, and fault causality.

This transforms equipment records from static inventories into relationship graphs that can be queried, traced, and used for reasoning.

### Configure the Neo4j Connector

In Device Agent, administrators can navigate to **Settings → Agent Bot → Connectors** to add and enable the Neo4j connector.

For this demo, Neo4j and EMQX run in local containers. Neo4j stores equipment relationships such as area membership, compressed air supply, and material transportation, while simulated devices report their current status and readings over MQTT.

Once the connection is configured, production line relationship data can be imported through Agent Bot, and device statuses can be displayed directly in the graph.

![Neo4j connector](https://assets.emqx.com/images/d58897ee0e4c0a7d7c3306437f4ccffc.png)

<center>Neo4j connector</center>

### Import Production Line Data and Review the Graph Data Model

After uploading production line data in APOC JSONL format through an Agent Bot conversation, the system generates an import draft.

Users first review the node types, relationship directions, and mappings through **Confirm Graph Data Model**. They can then inspect the data preview before confirming the import into Neo4j.

The model in this example contains three types of nodes: equipment, device agents, and areas. The import receipt confirms 17 of 17 records, including six nodes and eleven relationships.

![Agent Bot conversation import. The preview card lists the samples, and the actual number imported is based on the completion receipt.](https://assets.emqx.com/images/f2658e514c3a36ccb9606344930aad4c.png)

<center>Agent Bot conversation import. The preview card lists the samples, and the actual number imported is based on the completion receipt.</center>

Note that this file describes production line relationships. In the current version, JSONL imports create workspace nodes. To bind these imported nodes to real devices, users must create new device nodes within the relevant device scope, specify the actual devices during creation, and connect the existing business relationships to the new nodes.

In this example, four devices are bound in this way, while the business relationships remain unchanged.

After completing the import, users can navigate to **Settings → Agent Bot → Graph Database → Browse Graph** to inspect nodes, relationships, and device bindings, verifying that the graph matches the actual equipment records.

![Graph database browser page](https://assets.emqx.com/images/3f8450cebeaa9c6acb37e38a662c79ab.png)

<center>Graph database browser page</center>

## Keeping the Graph in Sync with the Factory Floor

Equipment knowledge graphs need to be maintained as production lines change. For example, when a new shift handover inspection is introduced in the packaging section, users can create a **Packaging Machine Shift Handover Inspection** node and establish a relationship from Packer 01 to that node.

When the inspection is discontinued, the relationship should be deleted first, followed by the node, to avoid leaving invalid references.

Device Agent provides two ways to maintain the graph.

### Add and Remove Nodes and Relationships Through the Settings Page

Under **Settings → Agent Bot → Graph Database**, users can manage nodes and relationships separately.

The node page allows users to enter information such as names and types. The relationship page lets them select the source node, target node, and relationship type.

Both additions and deletions can be previewed before changes are confirmed. If a node still has connected relationships, those relationships should first be removed from the relationship page before deleting the node.

![settings-graph-node-add.png](https://assets.emqx.com/images/66ef2e233c3f25acf12587f1fc5cb038.png)

### Submit Graph Changes Through Agent Bot Conversations

Users can also describe graph changes directly in an Agent Bot conversation. For example:

> Add a packaging section inspection reminder and link it to Packer 01.

Agent Bot generates a change card showing the relationship graph before and after the proposed modification for review.

The same approach applies when removing graph elements. Users can specify which relationship or node to delete, review the resulting change card, and then submit the changes.

![agent-bot-graph-add.png](https://assets.emqx.com/images/d4d831f43879f68934ffe4e006e546c8.png)

## Combining Knowledge Graphs with Real-Time Data to Understand the Factory Floor

Equipment knowledge graphs answer how devices are related, while real-time equipment data shows how they are currently operating.

Only by combining the two can AI access both equipment relationships and operational status, providing more complete context for on-site queries.

The process involves three main components:

| Component | Responsibility | Example |
| --- | --- | --- |
| **Agent Bot** | Receive operator queries, determine whether to investigate the entire production line or an individual device, and present the results. | Explore the entire production line or select Packer 01 to focus on that device. |
| **Graph service** | Identify relevant equipment and the relationships between them based on the query scope. | Identify Filler 01 as the upstream supplier to Packer 01. |
| **Device management service** | Receive device reports over MQTT and provide online status and the latest readings. | Retrieve Packer 01's online status, current speed, and instantaneous output. |

The relationship between graph data and real-time device data relies on a device binding mechanism.

Equipment references in the graph are matched against device records in the device management service using the device type ID and device ID. Once a match is found, the page can display real-time readings, including online status, speed, and output, on the corresponding graph nodes.

Operators can therefore first trace the material supply relationships to identify potentially problematic equipment, then check the last reported time and latest readings to determine whether the data is reliable and whether the equipment is operating abnormally.

As the production line changes, users only need to update relationships such as material supply, compressed air supply, or area membership in the graph. Real-time device status continues to arrive over MQTT and refresh automatically.

## Extending Equipment Knowledge Graphs Beyond PET Bottling Lines

In the PET bottling line demo, the equipment knowledge graph already supports relationship-based reasoning, from identifying reduced packaging output to investigating upstream equipment.

With further expansion, this capability can support a broader range of maintenance and production coordination scenarios.

- **Maintenance impact assessment:** By including multiple production lines served by the same air compressor in the graph, operators can trace compressed air supply relationships before scheduled maintenance to identify potentially affected filling sections and coordinate shutdown windows with the relevant teams.
- **Alarm-assisted troubleshooting:** Alarms, equipment trends, and graph queries can be integrated into a single workflow. When packaging output drops, the system can first identify direct upstream equipment and then retrieve equipment trends from the same period, helping operators determine where to investigate.
- **Shift handovers and maintenance:** The graph can maintain relationships between equipment, inspection items, work instructions, and spare parts. During shift handovers, personnel can retrieve outstanding inspection items for a device. During maintenance, they can find the relevant manuals or spare parts by equipment model.

When deploying this approach on an initial production line, enterprises can start by verifying basic relationships, including equipment IDs, compressed air and material supply directions, and area assignments.

Once these relationships are accurately maintained, alarms, inspections, and work orders can be gradually integrated. On-site personnel can then use real equipment issues to verify whether the graph reduces the time spent searching for information and identifying related equipment.

Device Agent can also be extended to integrate third-party graph databases or digital twin platforms, such as Azure Digital Twins. This brings existing equipment models, relationship data, and business system capabilities into the same query and reasoning workflow, enabling on-demand integration and rapid expansion across more production lines, equipment types, and maintenance scenarios.

## Key Benefits of Equipment Knowledge Graphs

### Faster Root Cause Identification and More Effective Alarm Correlation

Knowledge graphs provide relationship awareness that traditional monitoring systems lack.

By placing anomalies within a computable network of process and physical relationships, the system can more quickly distinguish primary causes from secondary effects, and original faults from propagated ones. This helps shorten root cause identification time and improve alarm correlation and consolidation.

### Capture Expert Knowledge and Make It Easier to Share

Effective decision-making on the factory floor has long depended on the experience of senior engineers.

Knowledge graphs make implicit reasoning explicit, structured, and reusable. Equipment dependencies, fault propagation paths, interlock logic, and diagnostic experience can all be captured as entities and relationships, turning individual expertise into organizational knowledge.

### Enable Closed-Loop Optimization and Agent Collaboration

The shift from asset trees to equipment knowledge graphs represents an evolution in how industrial systems digitally represent the physical world.

An asset tree answers where equipment is and who manages it. An equipment knowledge graph answers how devices are connected, how anomalies propagate, and how AI can act.

For Device Agent, equipment knowledge graphs are essential infrastructure for high-quality retrieval, explainable reasoning, and trustworthy decision-making.

## Conclusion

When AI can understand physical topologies, process logic, and fault causality within the constraints of a knowledge graph, it gains analytical capabilities that more closely reflect how engineers understand the factory floor.

This improves not only individual diagnostics but also creates opportunities for coordinated optimization across systems, equipment, and production stages.

More fundamentally, a knowledge graph is not simply a way to organize industrial data. It provides a cognitive foundation connecting equipment status, production processes, and business objectives.

By bringing field experience, mechanistic models, and real-time data together in a reasoning-enabled semantic network, AI can make more consistent judgments under complex operating conditions and gradually evolve from analytical assistance toward collaborative decision-making.

In the next article, we will focus on **putting Device Agent into practice for industrial equipment maintenance**. We will explore how to combine high-frequency multi-sensor monitoring at the edge, hybrid diagnostic approaches integrating mechanistic models and neural networks, natural language workflow orchestration, and Lark work order integration to establish an end-to-end process for handling equipment anomalies.

**Other articles in this series:**

- [https://www.emqx.com/en/blog/device-agent-industrial-equipment-om](https://www.emqx.com/en/blog/device-agent-industrial-equipment-om)
- [https://www.emqx.com/en/blog/device-agent-industrial-device-configuration](https://www.emqx.com/en/blog/device-agent-industrial-device-configuration)

<section class="promotion">
    <div>
        Talk to an Expert
    </div>
    <a href="https://www.emqx.com/en/contact?product=solutions" class="button is-gradient">Contact Us →</a>
</section>
