Local Peering Gateway (LPG) in OCI – Overview

A Local Peering Gateway (LPG) in Oracle Cloud Infrastructure (OCI) allows private communication between two Virtual Cloud Networks (VCNs) within the same region, without traversing the public internet.

🔹 What it Does:
Enables low-latency, secure traffic flow between two VCNs in the same region.

Bypasses the need for internet gateways or NAT.

Commonly used for microservices or multi-tier applications split across VCNs (e.g., app tier in one VCN, DB in another).

🔹 Key Use Case Example:
VCN-A hosts an application server.

VCN-B hosts a database.

An LPG enables private connectivity between them without public exposure.

🔹 Diagram: