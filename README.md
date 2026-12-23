<div align="center">

# 🧭 OSPF Redistribution with Route-Maps
### Different Metric and Type for Odd, Even and One Special Network – EVE-NG

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![EVE-NG](https://img.shields.io/badge/EVE--NG-Lab-blue?style=for-the-badge)
![Route-Map](https://img.shields.io/badge/Policy-Route--Map-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 🎯 Project Overview

A distribute-list can only permit or deny a route. A **route-map** can also **change** it. In this lab, R1 redistributes 16 static routes into OSPF, and one route-map gives them three different treatments:

| Networks | External type | Metric set | Cost on R2 |
|---|---|---|---|
| Odd (1 – 15) | E2 | 100 | 100 |
| Even (2 – 14) | E1 | 200 | 201 |
| 192.168.16.0 | E2 | 11 | 11 |

| Item | Detail |
|---|---|
| Platform | EVE-NG, Cisco 7200 (IOS 15.2(4)S6) |
| R1 (ASBR) / R2 | Fa0/0 – 1.1.1.1 / 1.1.1.2 |

## 🗺️ Topology

![Topology](topology.png)

> 📝 The diagram lists the routes as `192.1.x.0`, but the lab uses **`192.168.x.0`**. The ACL numbers in the diagram's task list also differ from the ones used below.

---

## ⚙️ Final Configuration (R1)

```cisco
access-list 1 permit 192.168.1.0 0.0.15.0   ! 0 - 15
access-list 2 permit 192.168.1.0 0.0.14.0   ! odd
access-list 3 permit 192.168.0.0 0.0.14.0   ! even
access-list 4 permit 192.168.0.0 0.0.31.0   ! 0 - 31, includes 16

route-map maaz permit 10
 match ip address 2
 set metric-type type-2
 set metric 100
route-map maaz permit 20
 match ip address 3
 set metric-type type-1
 set metric 200
route-map maaz permit 30
 match ip address 4
 set metric 11

router ospf 1
 redistribute static subnets route-map maaz
```

ACL 4 also covers the odd and even networks, but they never reach sequence 30. A route-map **stops at the first match**.

---

## ✅ Step by Step

### 1. The access lists
![ACLs](01-access-lists.png)

### 2. First route-map: networks 1 – 15, metric 500
![Match](02-route-map-match.png)
![Set metric](03-set-metric-500.png)
![Redistribute](04-redistribute-route-map.png)

**Result: 192.168.16.0 is missing**
![Missing 16](05-r2-network-16-missing.png)

It does not match ACL 1, and a route-map ends with an **implicit deny**.

### 3. Bring network 16 back
![Permit 20](06-permit-20-metric-1000.png)

`route-map maaz permit 20` with **no match** line matches everything that is left.

![16 is back](07-r2-network-16-metric-1000.png)

### 4. New policy: odd networks, E2, metric 100
![Odd config](08-odd-e2-metric-100.png)
![Odd result](09-r2-odd-only.png)

Only the odd networks remain at this stage. Sequence 20 is configured again in the next step.

### 5. Even networks, E1, metric 200
![Even config](10-even-e1-metric-200.png)
![Odd and even](11-r2-odd-e2-even-e1.png)

The even routes show **201**, not 200: E1 adds the cost of the link to R1. The odd E2 routes stay at exactly 100.

### 6. Network 16, metric 11
![Permit 30](12-permit-30-network-16.png)
![Final table](13-r2-final-table.png)

All 16 networks are present, with three different policies.

---

## 🏆 Key Takeaways

1. `match` selects the routes, `set` changes them.
2. Sequences are read in order and the first match wins.
3. There is a hidden deny at the end. A missing route is often a missing `permit`.
4. A `permit` with no `match` line is a catch-all.
5. Number the sequences 10, 20, 30, so you can insert a rule later.

**Related labs:** [Distribute-list out](https://github.com/Maazkhan7/OSPF-Distribute-List-Out-Filtering-Redistributed-Routes-on-the-ASBR) · [E1 redistribution](https://github.com/Maazkhan7/OSPF-External-Route-Redistribution-Type-1-E1-Cost-Grows-Per-Hop)

## 📁 Files

| File | Description |
|---|---|
| `topology.png`, `01` – `13` `.png` | Topology and test screenshots |
| `ospf-route-map-eve-ng-lab.zip` | EVE-NG lab export (topology only, no saved device configurations) |

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7)

</div>
