## Introduction

This project presents a lightweight, health-aware load balancing system designed to provide reliable and fault-tolerant routing between clients and a dynamic pool of backend servers.

Unlike traditional load balancers that rely on complex algorithms or passive failure detection, this system actively monitors server status through periodic health checks to maintain an up-to-date view of server availability and workload.

By selecting the first active and non-busy server for each incoming client, the system ensures predictable behavior, avoids overload, and automatically removes unresponsive servers from the pool. The result is a simple yet robust load-balancing mechanism that supports scalable client–server interactions while remaining easy to operate, debug, and extend.

## IDEA 

The core idea of the system is to build a lightweight, health-aware load balancer that mediates between clients and a pool of backend servers. The load balancer maintains awareness of server availability and workload through active health and busy-state checks.

When a client connects, the load balancer identifies the first available server and assigns the client to it. If a server becomes unresponsive or fails to respond to health probes, it is automatically removed from the server pool. This design ensures:

Reliable routing of client requests to operational servers

Prevention of overload by avoiding busy servers for new tasks

Fault tolerance through dynamic server removal

Simple, deterministic behavior that is easy to maintain and verify

## DESIGN

CLIENT
- Entities that request connections to backend servers
  
LOADBALANCER
- Receives client requests

Performs health checks on all available servers

Removes unresponsive servers from the pool

Selects the first free and active server

Assigns clients to the selected server

BACKENDSERVER
- Listens for health-check messages

Responds with its availability state

Is removed from the pool if it becomes unresponsive.

## IMPLEMENTATION

The load balancer is launched first and listens for server registrations on port 9000.

Backend servers register themselves with the load balancer upon startup.

Server information such as IP address, port number, and current state is stored in a structured format and inserted into a maintained server pool list.

The load balancer listens for client connections on port 8000.

When a client requests a connection, the load balancer performs health checks on all servers and removes any that are unresponsive.

Busy servers remain in the pool but are excluded from selection.

The first free and active server is chosen and its IP address and port number are sent to the client.

The client then connects directly to the assigned backend server and begins communication.

If no free servers are available, the client is informed that no servers are currently accessible.

## SUMMARY
This project implements a lightweight, health-aware load balancing system that efficiently routes clients to a pool of backend servers. The load balancer maintains an up-to-date view of server health and workload by performing active health checks and monitoring each server’s busy state.

Servers register themselves with the load balancer at startup, and their status—including IP address, port, and availability—is stored in a maintained server list. When a client connects, the load balancer evaluates all servers, removes any unresponsive nodes, and selects the first active, non-busy server to handle the request.

The client is then provided with the server’s connection details and communicates directly with that backend server. If no servers are available at the time of the request, the client is informed accordingly.

Overall, the system ensures reliable request routing, prevents server overload, and provides fault tolerance through dynamic server removal, while maintaining deterministic and easily maintainable behavior.
