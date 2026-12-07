# Networking

## VPC building blocks

- **VPC** — an isolated virtual network in AWS.
- **Subnet** — a range of IP addresses within a VPC, associated with an Availability Zone.
- **Internet Gateway (IGW)** — enables internet connectivity for resources with suitable routes and addressing.
- **NAT Gateway** — allows resources in a private subnet to initiate supported outbound connections without accepting unsolicited inbound internet connections.
- **Route table** — contains rules that direct network traffic.
- **Security group** — stateful virtual firewall associated with supported resources.
- **Network ACL (NACL)** — stateless traffic filter associated with a subnet.

## Public and private subnet concepts

| Feature | Public subnet | Private subnet |
|---|---|---|
| Route to an Internet Gateway | Typically present | Not present for direct internet access |
| Public IP address | May be assigned when configured | Typically not assigned |
| Direct inbound internet reachability | Depends on routing, addressing, and security rules | Not directly reachable through an IGW route |

A subnet is not public solely because of its name; routing and resource configuration determine connectivity.

## CIDR reference

| CIDR | Total IPv4 addresses | Addresses available in a typical AWS subnet |
|---|---:|---:|
| `/24` | 256 | 251 |
| `/23` | 512 | 507 |
| `/16` | 65,536 | 65,531 |

AWS reserves five IPv4 addresses in each subnet.
