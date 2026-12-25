# 🗺️ Kubernetes Cluster Network Topology & Architecture Reference

> **Calico CNI IPIP Overlay (`10.244.0.0/16`, MTU `1480`)** • **Underlay (`10.0.0.0/24`, MTU `1500`)** • **CRI-O / Ubuntu 26.10 `arm64`**

---

## 🏗️ Complete Cluster Network Topology Diagram (GitHub Native Mermaid)

```mermaid
flowchart TB
    classDef client fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    classDef pod fill:#112240,stroke:#2dd4bf,stroke-width:1.5px,color:#f1f5f9
    classDef iface fill:#1e293b,stroke:#64748b,stroke-width:1px,color:#cbd5e1

    Client["🌍 External User / Internet Client<br/>North-South Ingress via NodePort (10.0.0.x:30080)"]:::client

    subgraph Underlay ["🔌 Underlay Network: 10.0.0.0/24 (ens160 • MTU 1500 • Broadcast 10.0.0.255)"]
        direction LR

        subgraph Master ["🖥️ kuber-master (Control Plane)<br/>v1.37.4 • cri-o://1.37.5 • arm64"]
            M_API["kube-apiserver & etcd<br/>HostNetwork: 10.0.0.130:6443"]:::pod
            M_DNS["coredns (2 replicas)<br/>Cluster DNS • kube-system"]:::pod
            M_VETH["veth Pairs (MTU 1480)<br/>cali109bbe95aec | cali99e287203d0 | calia8ff2878bf9"]:::iface
            M_TUN["tunl0: 10.244.56.192/32 (Calico IPIP • MTU 1480)"]:::iface
            M_NIC["ens160: 10.0.0.130/24 | MAC 00:0c:29:30:27:1a"]:::iface
        end

        subgraph Worker1 ["⚙️ worker-node-01<br/>v1.36.8 • cri-o://1.36.10 • arm64"]
            W1_P1["webapp-01<br/>10.244.126.193"]:::pod
            W1_P2["hello-app-guaranteed<br/>10.244.126.194"]:::pod
            W1_VETH["veth Pairs (MTU 1480)<br/>cali3d33ba4f007 | calia84d170418c"]:::iface
            W1_TUN["tunl0: 10.244.126.192/32 (Calico IPIP • MTU 1480)"]:::iface
            W1_NIC["ens160: 10.0.0.131/24 | MAC 00:0c:29:26:f8:d0"]:::iface
        end

        subgraph Worker2 ["⚙️ worker-node-02<br/>v1.36.8 • cri-o://1.36.10 • arm64"]
            W2_P1["hello-app-burstable<br/>10.244.2.129"]:::pod
            W2_P2["hello-app-besteffort<br/>10.244.2.130"]:::pod
            W2_VETH["veth Pairs (MTU 1480)<br/>calic00499839c1 | calie9fbdfeece7"]:::iface
            W2_TUN["tunl0: 10.244.2.128/32 (Calico IPIP • MTU 1480)"]:::iface
            W2_NIC["ens160: 10.0.0.132/24 | MAC 00:0c:29:b2:c2:43"]:::iface
        end
    end

    Client ==>|"NodePort :30080"| Worker1
    Client ==>|"NodePort :30080"| Worker2
    W1_TUN <==>|"IPIP Tunnel (IP Proto 4)"| W2_TUN
    M_TUN <==>|"Control Plane / CoreDNS"| W1_TUN
    M_TUN <==>|"Control Plane / CoreDNS"| W2_TUN
```

---

## 🖥️ Node, Pod & Interface Reference Matrix

| Node Name | Role | Kubernetes & Runtime | Underlay NIC (`ens160`) | MAC Address | Calico Tunnel (`tunl0`) | Pods & `veth` Pairs (MTU `1480`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`kuber-master`** | Control Plane | `v1.37.4`<br/>`cri-o://1.37.5` (`arm64`) | `10.0.0.130/24`<br/>MTU `1500` | `00:0c:29:30:27:1a` | `10.244.56.192/32`<br/>MTU `1480` | • `kube-apiserver` & `etcd` (`HostNetwork: 10.0.0.130:6443`)<br/>• `coredns` (2 replicas, `kube-system`)<br/>• `cali109bbe95aec`, `cali99e287203d0`, `calia8ff2878bf9` |
| **`worker-node-01`** | Worker Node | `v1.36.8`<br/>`cri-o://1.36.10` (`arm64`) | `10.0.0.131/24`<br/>MTU `1500` | `00:0c:29:26:f8:d0` | `10.244.126.192/32`<br/>MTU `1480` | • `webapp-01` (`10.244.126.193` ↔ `cali3d33ba4f007`)<br/>• `hello-app-guaranteed` (`10.244.126.194` ↔ `calia84d170418c`) |
| **`worker-node-02`** | Worker Node | `v1.36.8`<br/>`cri-o://1.36.10` (`arm64`) | `10.0.0.132/24`<br/>MTU `1500` | `00:0c:29:b2:c2:43` | `10.244.2.128/32`<br/>MTU `1480` | • `hello-app-burstable` (`10.244.2.129` ↔ `calic00499839c1`)<br/>• `hello-app-besteffort` (`10.244.2.130` ↔ `calie9fbdfeece7`) |

---

## 🔍 MTU, Routing & Encapsulation Rules

* **Underlay Network (`10.0.0.0/24`):** Physical/virtual NIC `ens160` operates at standard Ethernet **MTU `1500`** with subnet broadcast `10.0.0.255`.
* **Calico IPIP Overlay (`10.244.0.0/16`):** Virtual tunnel interface `tunl0` and all Pod `veth` pairs (`cali*`) operate at **MTU `1480`**, reserving **20 bytes** for the outer IPv4 header (`IP Protocol 4`).
* **Intra-Node vs. Cross-Node Routing:**
  * **Intra-Node (Same Host):** Packets pass directly between local `cali*` interfaces via the host Linux routing table without `tunl0` encapsulation.
  * **Cross-Node (East-West):** Packets route through `tunl0`, receive a 20-byte outer IPv4 header (`Src: Host ens160 IP` → `Dst: Target Host ens160 IP`), transit `10.0.0.0/24`, and are decapsulated by the receiving node's `tunl0`.
  * **External Ingress (North-South):** Traffic entering `ens160` on `NodePort :30080` undergoes `kube-proxy` `DNAT` (to target Pod IP) and `SNAT/MASQUERADE` before forwarding.

---

## 📄 Static Topology HTML Source (`kubernetes-cluster-topology.html`)

Save the HTML block below if you want a standalone static topology dashboard with animated wire indicators and interactive node/interface inspection:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kubernetes Cluster Network Topology</title>
  <style>
    :root {
      --bg-navy: #060b19;
      --bg-card: #0c162d;
      --bg-panel: #101e3c;
      --border-cyan: #1e3a5f;
      --accent-cyan: #00d4ff;
      --accent-teal: #2dd4bf;
      --text-main: #f1f5f9;
      --text-muted: #94a3b8;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, monospace;
      background: radial-gradient(circle at top, #0d1b38 0%, var(--bg-navy) 70%);
      color: var(--text-main);
      padding: 20px;
      line-height: 1.5;
    }
    .container { max-width: 1360px; margin: 0 auto; }
    header { border-bottom: 1px solid var(--border-cyan); padding-bottom: 14px; margin-bottom: 18px; }
    header h1 {
      font-size: 1.55rem;
      background: linear-gradient(90deg, var(--accent-cyan), var(--accent-teal));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .subtitle { color: var(--text-muted); font-size: 0.88rem; margin-top: 4px; }
    .topology-wrapper {
      background: var(--bg-card); border: 1px solid var(--border-cyan);
      border-radius: 12px; padding: 18px; margin-bottom: 18px;
    }
    .external-bar {
      display: flex; justify-content: center; margin-bottom: 16px;
    }
    .external-card {
      background: var(--bg-panel); border: 1.5px solid #26466d; border-radius: 8px;
      padding: 10px 22px; text-align: center;
    }
    .underlay-box { border: 1.5px dashed #2b527e; border-radius: 10px; padding: 14px; background: rgba(6, 11, 25, 0.55); }
    .underlay-title { font-size: 0.82rem; color: var(--accent-cyan); margin-bottom: 12px; font-weight: 600; }
    .wire-stage { height: 48px; margin-bottom: 12px; background: #081022; border: 1px solid #1b3354; border-radius: 8px; overflow: hidden; }
    svg { width: 100%; height: 100%; display: block; }
    .nodes-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(340px, 1fr)); gap: 14px; }
    .node-card { background: #0b152b; border: 1px solid #244268; border-radius: 10px; padding: 14px; display: flex; flex-direction: column; gap: 10px; }
    .node-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #1c3454; padding-bottom: 8px; }
    .node-header h3 { font-size: 1rem; color: #fff; }
    .node-meta { font-size: 0.75rem; color: var(--text-muted); }
    .pod-list { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
    .pod-card { background: var(--bg-panel); border: 1px solid #26466d; border-radius: 8px; padding: 10px; }
    .pod-title { font-size: 0.82rem; font-weight: 700; color: #fff; }
    .pod-ip { font-size: 0.76rem; color: var(--accent-teal); }
    .iface-box { background: #070e1d; border: 1px solid #1a2f4d; border-radius: 6px; padding: 7px 10px; font-size: 0.76rem; color: #cbd5e1; }
    .iface-label { color: var(--accent-cyan); font-weight: 600; }
    @keyframes dashFlow { to { stroke-dashoffset: -36; } }
    .animated-wire { stroke-dasharray: 10 8; animation: dashFlow 0.9s linear infinite; }
  </style>
</head>
<body>
<div class="container">
  <header>
    <h1>Kubernetes Cluster Network Topology</h1>
    <div class="subtitle">Calico IPIP Overlay (10.244.0.0/16, MTU 1480) • Underlay (10.0.0.0/24, MTU 1500) • CRI-O / Ubuntu 26.10 arm64</div>
  </header>

  <div class="topology-wrapper">
    <div class="external-bar">
      <div class="external-card">
        <div class="pod-title">🌍 External User / Internet Client</div>
        <div class="pod-ip">North-South Traffic via NodePort (10.0.0.x:30080)</div>
      </div>
    </div>

    <div class="underlay-box">
      <div class="underlay-title">Underlay Network: 10.0.0.0/24 (ens160 • MTU 1500 • Broadcast 10.0.0.255)</div>
      <div class="wire-stage">
        <svg viewBox="0 0 1000 48" preserveAspectRatio="none">
          <line x1="40" y1="24" x2="960" y2="24" stroke="#1e3a5f" stroke-width="3" />
          <line x1="40" y1="24" x2="960" y2="24" stroke="#00d4ff" stroke-width="3" class="animated-wire" />
          <circle r="5" fill="#2dd4bf">
            <animateMotion dur="2.4s" repeatCount="indefinite" path="M 40 24 L 960 24" />
          </circle>
        </svg>
      </div>

      <div class="nodes-grid">
        <div class="node-card">
          <div class="node-header">
            <h3>kuber-master (Control Plane)</h3>
            <span class="node-meta">v1.37.4 • cri-o://1.37.5 • arm64</span>
          </div>
          <div class="pod-list">
            <div class="pod-card">
              <div class="pod-title">kube-apiserver &amp; etcd</div>
              <div class="pod-ip">HostNetwork: 10.0.0.130:6443</div>
            </div>
            <div class="pod-card">
              <div class="pod-title">coredns (2 replicas)</div>
              <div class="pod-ip">Cluster DNS • kube-system</div>
            </div>
          </div>
          <div class="iface-box"><span class="iface-label">veth Pairs (MTU 1480):</span> cali109bbe95aec | cali99e287203d0 | calia8ff2878bf9</div>
          <div class="iface-box"><span class="iface-label">tunl0:</span> 10.244.56.192/32 • Calico IPIP Tunnel (MTU 1480)</div>
          <div class="iface-box"><span class="iface-label">ens160:</span> 10.0.0.130/24 • MAC 00:0c:29:30:27:1a (MTU 1500)</div>
        </div>

        <div class="node-card">
          <div class="node-header">
            <h3>worker-node-01</h3>
            <span class="node-meta">v1.36.8 • cri-o://1.36.10 • arm64</span>
          </div>
          <div class="pod-list">
            <div class="pod-card">
              <div class="pod-title">webapp-01</div>
              <div class="pod-ip">10.244.126.193</div>
            </div>
            <div class="pod-card">
              <div class="pod-title">hello-app-guaranteed</div>
              <div class="pod-ip">10.244.126.194</div>
            </div>
          </div>
          <div class="iface-box"><span class="iface-label">veth Pairs (MTU 1480):</span> cali3d33ba4f007 | calia84d170418c</div>
          <div class="iface-box"><span class="iface-label">tunl0:</span> 10.244.126.192/32 • Calico IPIP Tunnel (MTU 1480)</div>
          <div class="iface-box"><span class="iface-label">ens160:</span> 10.0.0.131/24 • MAC 00:0c:29:26:f8:d0 (MTU 1500)</div>
        </div>

        <div class="node-card">
          <div class="node-header">
            <h3>worker-node-02</h3>
            <span class="node-meta">v1.36.8 • cri-o://1.36.10 • arm64</span>
          </div>
          <div class="pod-list">
            <div class="pod-card">
              <div class="pod-title">hello-app-burstable</div>
              <div class="pod-ip">10.244.2.129</div>
            </div>
            <div class="pod-card">
              <div class="pod-title">hello-app-besteffort</div>
              <div class="pod-ip">10.244.2.130</div>
            </div>
          </div>
          <div class="iface-box"><span class="iface-label">veth Pairs (MTU 1480):</span> calic00499839c1 | calie9fbdfeece7</div>
          <div class="iface-box"><span class="iface-label">tunl0:</span> 10.244.2.128/32 • Calico IPIP Tunnel (MTU 1480)</div>
          <div class="iface-box"><span class="iface-label">ens160:</span> 10.0.0.132/24 • MAC 00:0c:29:b2:c2:43 (MTU 1500)</div>
        </div>
      </div>
    </div>
  </div>
</div>
</body>
</html>
```
