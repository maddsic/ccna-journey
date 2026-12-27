# Lab: Static Routing (Next-Hop Configuration)

## Overview
Configured end-to-end Layer 3 reachability across three Cisco routers (**R1**, **R2**, and **R3**) in Packet Tracer using static routes (`ip route`) pointing to each link's next-hop IP address.

## What I Configured
- **R1:** Added static routes to reach `10.1.0.0/24` and `10.1.1.0/24` using the next-hop address.
- **R2:** Added static routes to reach `10.0.1.0/24`, `10.0.2.0/24`, and `10.1.1.0/24` using the next-hop address.
- **R3:** Added static routes to reach `10.0.0.0/24`, `10.0.1.0/24`, and `10.0.2.0/24` using the next-hop address.

## Key Concepts Practiced
- Manual static route syntax: `ip route <destination-network> <subnet-mask> <next-hop-ip>`
- Ensuring bidirectional routing so packets can reach the destination *and* return back to the source
- Verifying installed static (`S`) routes with `show ip route`

## Configurations

### R1
```text
R1#sh run | include ip route
ip route 10.1.0.0 255.255.255.0 10.0.0.2 
ip route 10.1.1.0 255.255.255.0 10.0.0.2 
```

### R2
```text
R2#sh run | include ip route
ip route 10.1.1.0 255.255.255.0 10.1.0.1 
ip route 10.0.1.0 255.255.255.0 10.0.0.1 
ip route 10.0.2.0 255.255.255.0 10.0.0.1 
```

### R3
```text
R3#sh run | include ip route
ip route 10.0.0.0 255.255.255.0 10.1.0.2 
ip route 10.0.1.0 255.255.255.0 10.1.0.2 
ip route 10.0.2.0 255.255.255.0 10.1.0.2 
```

### R1
```text
R1#trace 10.1.1.10
Type escape sequence to abort.
Tracing the route to 10.1.1.10

  1   10.0.0.2        0 msec    0 msec    0 msec    
  2   10.1.0.1        0 msec    0 msec    0 msec    
  3   10.1.1.10       0 msec    0 msec    0 msec 
```

### R2
```text
R2#trace 10.0.1.10
Type escape sequence to abort.
Tracing the route to 10.0.1.10

  1   10.0.0.1        0 msec    0 msec    0 msec    
  2   10.0.1.10       0 msec    0 msec    1 msec 
```

### 3
```text
R3#trace 10.0.1.10
Type escape sequence to abort.
Tracing the route to 10.0.1.10

  1   10.1.0.2        0 msec    0 msec    0 msec    
  2   10.0.0.1        0 msec    0 msec    0 msec    
  3   10.0.1.10       0 msec    0 msec    0 msec 
```





![Topology](topology.png)
