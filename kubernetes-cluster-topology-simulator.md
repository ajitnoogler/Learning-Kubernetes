# 🌐 Kubernetes Cluster Network Topology & Live Traffic Simulator

> **Calico IPIP Overlay (`10.244.0.0/16`, MTU `1480`)** • **Underlay (`10.0.0.0/24`, MTU `1500`)** • **CRI-O / Ubuntu 26.10 `arm64`**

---

## ⚠️ GitHub Rendering & Interactive Execution Note

GitHub automatically strips `<script>` tags and interactive DOM event listeners from `.md` files for security. To preserve **100% of your GitHub-compatible Markdown documentation** alongside **live packet animation**, **click-to-select Source & Destination Pods**, and **wire header inspection**, this file includes:

1. **GitHub-Native Architecture Diagram (Mermaid):** Renders directly in GitHub repositories.
2. **Cluster Inventory & Packet Trace Breakdown:** Structured tables and ASCII wire header diagrams for instant reference.
3. **Complete Self-Contained Interactive Simulator (`index.html`):** Ready to save and host via **GitHub Pages** (`Settings → Pages → main / (root)`).

---

## 🏗️ Cluster Topology Diagram (GitHub Native Mermaid)

```mermaid
flowchart TB
    classDef client fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    classDef pod fill:#112240,stroke:#2dd4bf,stroke-width:1.5px,color:#f1f5f9
    classDef iface fill:#1e293b,stroke:#64748b,stroke-width:1px,color:#cbd5e1

    Client["🌍 External User / Internet Client<br/>North-South Traffic via NodePort (10.0.0.x:30080)"]:::client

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

    Client ==>|"North-South (NodePort :30080)"| Worker1
    Client ==>|"North-South (NodePort :30080)"| Worker2
    W1_TUN <==>|"East-West (IPIP Tunnel • IP Proto 4)"| W2_TUN
    M_TUN <==>|"Control Plane / DNS Query"| W1_TUN
```

---

## 🖥️ Cluster Node & Interface Inventory

| Node Name | Role | K8s & Runtime | `ens160` Underlay IP (MTU `1500`) | `ens160` MAC Address | `tunl0` Calico IPIP (MTU `1480`) | Active Pods & `veth` Interfaces |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`kuber-master`** | Control Plane | `v1.37.4`<br/>`cri-o://1.37.5` (`arm64`) | `10.0.0.130/24` | `00:0c:29:30:27:1a` | `10.244.56.192/32` | • `kube-apiserver` & `etcd` (`HostNetwork: 10.0.0.130:6443`)<br/>• `coredns` (2 replicas, `kube-system`)<br/>• `cali109bbe95aec`, `cali99e287203d0`, `calia8ff2878bf9` |
| **`worker-node-01`** | Worker Node | `v1.36.8`<br/>`cri-o://1.36.10` (`arm64`) | `10.0.0.131/24` | `00:0c:29:26:f8:d0` | `10.244.126.192/32` | • `webapp-01` (`10.244.126.193` ↔ `cali3d33ba4f007`)<br/>• `hello-app-guaranteed` (`10.244.126.194` ↔ `calia84d170418c`) |
| **`worker-node-02`** | Worker Node | `v1.36.8`<br/>`cri-o://1.36.10` (`arm64`) | `10.0.0.132/24` | `00:0c:29:b2:c2:43` | `10.244.2.128/32` | • `hello-app-burstable` (`10.244.2.129` ↔ `calic00499839c1`)<br/>• `hello-app-besteffort` (`10.244.2.130` ↔ `calie9fbdfeece7`) |

---

## 📦 Wire Header & Encapsulation Reference

```text
+---------------------------------------------------------------------------------------------------+
| Ethernet Frame (L2 Underlay)                                                                      |
| Src MAC: 00:0c:29:26:f8:d0 (worker-node-01)  -->  Dst MAC: 00:0c:29:b2:c2:43 (worker-node-02)     |
+---------------------------------------------------------------------------------------------------+
| Outer IPv4 Header (20 Bytes • Underlay • Protocol: 4 [IP-in-IP])                                  |
| Src IP: 10.0.0.131 (worker-node-01 ens160)   -->  Dst IP: 10.0.0.132 (worker-node-02 ens160)      |
+---------------------------------------------------------------------------------------------------+
| Inner IPv4 Header (20 Bytes • Calico Overlay • Max MSS 1440 / MTU 1480)                           |
| Src IP: 10.244.126.193 (webapp-01)           -->  Dst IP: 10.244.2.129 (hello-app-burstable)      |
+---------------------------------------------------------------------------------------------------+
| TCP / UDP Payload (Up to 1460 Bytes)                                                              |
+---------------------------------------------------------------------------------------------------+
```

---

## 🎮 Interactive Traffic Simulator Source (`index.html`)

Save the HTML block below as `index.html` in your GitHub repository and enable **GitHub Pages** to launch the live interactive simulator with animated packet transit, pod click selection, and `⇆ Swap` endpoint routing.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kubernetes Cluster Network Topology & Traffic Simulator</title>
  <style>
    :root {
      --bg-navy: #060b19;
      --bg-card: #0c162d;
      --bg-panel: #101e3c;
      --border-cyan: #1e3a5f;
      --accent-cyan: #00d4ff;
      --accent-teal: #2dd4bf;
      --accent-amber: #f59e0b;
      --accent-purple: #a855f7;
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
    .controls {
      display: flex; flex-wrap: wrap; gap: 12px; align-items: center;
      background: var(--bg-card); border: 1px solid var(--border-cyan);
      border-radius: 10px; padding: 12px 16px; margin-bottom: 16px;
    }
    .control-group { display: flex; flex-direction: column; gap: 4px; min-width: 220px; }
    .control-group label { font-size: 0.75rem; color: var(--accent-teal); text-transform: uppercase; letter-spacing: 0.05em; }
    select, button {
      background: var(--bg-panel); color: var(--text-main);
      border: 1px solid var(--border-cyan); border-radius: 6px;
      padding: 8px 12px; font-size: 0.85rem; cursor: pointer;
    }
    button:hover, select:hover { border-color: var(--accent-cyan); }
    .btn-swap { margin-top: 18px; background: linear-gradient(135deg, #0284c7, #0d9488); border: none; font-weight: 600; }
    .flow-badge {
      margin-left: auto; padding: 6px 12px; border-radius: 20px; font-size: 0.8rem; font-weight: 600;
      background: rgba(0, 212, 255, 0.12); border: 1px solid var(--accent-cyan); color: var(--accent-cyan);
    }
    .topology-wrapper {
      position: relative; background: var(--bg-card); border: 1px solid var(--border-cyan);
      border-radius: 12px; padding: 18px; margin-bottom: 18px;
    }
    .external-bar { display: flex; justify-content: center; margin-bottom: 16px; }
    .endpoint-card {
      background: var(--bg-panel); border: 1.5px solid #26466d; border-radius: 8px;
      padding: 10px 14px; cursor: pointer; transition: all 0.2s ease; position: relative;
    }
    .endpoint-card:hover { border-color: var(--accent-cyan); transform: translateY(-1px); }
    .endpoint-card.is-source { border-color: var(--accent-cyan); box-shadow: 0 0 14px rgba(0, 212, 255, 0.35); }
    .endpoint-card.is-dest { border-color: var(--accent-teal); box-shadow: 0 0 14px rgba(45, 212, 191, 0.35); }
    .role-tag {
      position: absolute; top: -9px; right: 8px; font-size: 0.68rem; font-weight: 700;
      padding: 1px 7px; border-radius: 4px; text-transform: uppercase;
    }
    .tag-src { background: var(--accent-cyan); color: #04101f; }
    .tag-dst { background: var(--accent-teal); color: #04101f; }
    .underlay-box { border: 1.5px dashed #2b527e; border-radius: 10px; padding: 14px; background: rgba(6, 11, 25, 0.55); }
    .underlay-title { font-size: 0.82rem; color: var(--accent-cyan); margin-bottom: 12px; font-weight: 600; }
    .wire-stage { height: 56px; margin-bottom: 12px; background: #081022; border: 1px solid #1b3354; border-radius: 8px; overflow: hidden; }
    svg { width: 100%; height: 100%; display: block; }
    .nodes-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(340px, 1fr)); gap: 14px; }
    .node-card { background: #0b152b; border: 1px solid #244268; border-radius: 10px; padding: 14px; display: flex; flex-direction: column; gap: 10px; }
    .node-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #1c3454; padding-bottom: 8px; }
    .node-header h3 { font-size: 1rem; color: #fff; }
    .node-meta { font-size: 0.75rem; color: var(--text-muted); }
    .pod-list { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
    .pod-title { font-size: 0.82rem; font-weight: 700; color: #fff; }
    .pod-ip { font-size: 0.76rem; color: var(--accent-teal); }
    .iface-box { background: #070e1d; border: 1px solid #1a2f4d; border-radius: 6px; padding: 7px 10px; font-size: 0.76rem; color: #cbd5e1; cursor: pointer; }
    .iface-box:hover { border-color: var(--accent-teal); }
    .iface-label { color: var(--accent-cyan); font-weight: 600; }
    .details-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(380px, 1fr)); gap: 14px; }
    .panel { background: var(--bg-card); border: 1px solid var(--border-cyan); border-radius: 10px; padding: 14px; }
    .panel h2 { font-size: 0.95rem; color: var(--accent-cyan); margin-bottom: 10px; border-bottom: 1px solid #1b3252; padding-bottom: 6px; }
    .step-item { font-size: 0.82rem; padding: 6px 0; border-bottom: 1px dashed #1a2e4a; }
    .step-item:last-child { border-bottom: none; }
    .header-layer { border-radius: 6px; padding: 8px 10px; margin-bottom: 8px; font-size: 0.78rem; }
    .layer-l2 { background: rgba(168, 85, 247, 0.12); border: 1px solid #a855f7; }
    .layer-outer { background: rgba(245, 158, 11, 0.12); border: 1px solid #f59e0b; }
    .layer-inner { background: rgba(0, 212, 255, 0.12); border: 1px solid #00d4ff; }
    @keyframes dashFlow { to { stroke-dashoffset: -36; } }
    .animated-wire { stroke-dasharray: 10 8; animation: dashFlow 0.9s linear infinite; }
  </style>
</head>
<body>
<div class="container">
  <header>
    <h1>Kubernetes Cluster Network Topology &amp; Traffic Simulator</h1>
    <div class="subtitle">Calico IPIP Overlay (10.244.0.0/16, MTU 1480) • Underlay (10.0.0.0/24, MTU 1500) • CRI-O / Ubuntu 26.10 arm64</div>
  </header>

  <div class="controls">
    <div class="control-group">
      <label for="srcSelect">Source Endpoint</label>
      <select id="srcSelect"></select>
    </div>
    <button class="btn-swap" id="swapBtn" title="Swap Source and Destination">⇆ Swap</button>
    <div class="control-group">
      <label for="dstSelect">Destination Endpoint</label>
      <select id="dstSelect"></select>
    </div>
    <div class="flow-badge" id="flowModeBadge">East-West Flow (Pod-to-Pod IPIP)</div>
  </div>

  <div class="topology-wrapper">
    <div class="external-bar">
      <div class="endpoint-card" data-ep="external" style="min-width: 360px; text-align: center;">
        <div class="pod-title">🌍 External User / Internet Client</div>
        <div class="pod-ip">North-South Traffic via NodePort (10.0.0.x:30080)</div>
      </div>
    </div>

    <div class="underlay-box">
      <div class="underlay-title">Underlay Network: 10.0.0.0/24 (ens160 • MTU 1500 • Broadcast 10.0.0.255)</div>
      <div class="wire-stage">
        <svg viewBox="0 0 1000 56" preserveAspectRatio="none">
          <line x1="40" y1="28" x2="960" y2="28" stroke="#1e3a5f" stroke-width="3" />
          <line id="activeWire" x1="40" y1="28" x2="960" y2="28" stroke="#00d4ff" stroke-width="3" class="animated-wire" />
          <circle r="6" fill="#2dd4bf">
            <animateMotion id="packetAnim" dur="2.2s" repeatCount="indefinite" path="M 40 28 L 960 28" />
          </circle>
          <text id="wireLabel" x="500" y="16" fill="#94a3b8" font-size="11" text-anchor="middle">
            Live Packet Transit: 10.0.0.131 (ens160) ➔ 10.0.0.132 (ens160) [Proto 4: IPIP]
          </text>
        </svg>
      </div>

      <div class="nodes-grid">
        <div class="node-card" data-node="kuber-master">
          <div class="node-header">
            <h3>kuber-master (Control Plane)</h3>
            <span class="node-meta">v1.37.4 • cri-o://1.37.5 • arm64</span>
          </div>
          <div class="pod-list">
            <div class="endpoint-card" data-ep="apiserver">
              <div class="pod-title">kube-apiserver &amp; etcd</div>
              <div class="pod-ip">HostNetwork: 10.0.0.130:6443</div>
            </div>
            <div class="endpoint-card" data-ep="coredns">
              <div class="pod-title">coredns (2 replicas)</div>
              <div class="pod-ip">Cluster DNS • kube-system</div>
            </div>
          </div>
          <div class="iface-box"><span class="iface-label">veth Pairs (MTU 1480):</span> cali109bbe95aec | cali99e287203d0 | calia8ff2878bf9</div>
          <div class="iface-box"><span class="iface-label">tunl0:</span> 10.244.56.192/32 • Calico IPIP Tunnel (MTU 1480)</div>
          <div class="iface-box"><span class="iface-label">ens160:</span> 10.0.0.130/24 • MAC 00:0c:29:30:27:1a (MTU 1500)</div>
        </div>

        <div class="node-card" data-node="worker-node-01">
          <div class="node-header">
            <h3>worker-node-01</h3>
            <span class="node-meta">v1.36.8 • cri-o://1.36.10 • arm64</span>
          </div>
          <div class="pod-list">
            <div class="endpoint-card" data-ep="webapp-01">
              <div class="pod-title">webapp-01</div>
              <div class="pod-ip">10.244.126.193</div>
            </div>
            <div class="endpoint-card" data-ep="hello-guaranteed">
              <div class="pod-title">hello-app-guaranteed</div>
              <div class="pod-ip">10.244.126.194</div>
            </div>
          </div>
          <div class="iface-box"><span class="iface-label">veth Pairs (MTU 1480):</span> cali3d33ba4f007 | calia84d170418c</div>
          <div class="iface-box"><span class="iface-label">tunl0:</span> 10.244.126.192/32 • Calico IPIP Tunnel (MTU 1480)</div>
          <div class="iface-box"><span class="iface-label">ens160:</span> 10.0.0.131/24 • MAC 00:0c:29:26:f8:d0 (MTU 1500)</div>
        </div>

        <div class="node-card" data-node="worker-node-02">
          <div class="node-header">
            <h3>worker-node-02</h3>
            <span class="node-meta">v1.36.8 • cri-o://1.36.10 • arm64</span>
          </div>
          <div class="pod-list">
            <div class="endpoint-card" data-ep="hello-burstable">
              <div class="pod-title">hello-app-burstable</div>
              <div class="pod-ip">10.244.2.129</div>
            </div>
            <div class="endpoint-card" data-ep="hello-besteffort">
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
    <p style="font-size: 0.78rem; color: var(--text-muted); margin-top: 10px;">
      Tip: Click directly on any pod box or the External Client card to alternate setting Source and Destination.
    </p>
  </div>

  <div class="details-grid">
    <div class="panel">
      <h2 id="traceTitle">Packet Flow Trace</h2>
      <div id="traceSteps"></div>
    </div>
    <div class="panel">
      <h2>Wire Header &amp; Encapsulation</h2>
      <div id="headerView"></div>
    </div>
    <div class="panel">
      <h2>Node / Interface Inspector</h2>
      <div id="inspectorView">Click any Node or Interface card above to inspect kernel routing, MTU, and MAC details.</div>
    </div>
  </div>
</div>

<script>
  const endpoints = {
    external: { name: "External Client", ip: "203.0.113.50", node: "internet", nodeIp: "203.0.113.50", mac: "Upstream Gateway", veth: "WAN", tunl: "N/A" },
    apiserver: { name: "kube-apiserver & etcd", ip: "10.0.0.130:6443", node: "kuber-master", nodeIp: "10.0.0.130", mac: "00:0c:29:30:27:1a", veth: "HostNetwork", tunl: "10.244.56.192" },
    coredns: { name: "coredns (kube-system)", ip: "10.244.56.195", node: "kuber-master", nodeIp: "10.0.0.130", mac: "00:0c:29:30:27:1a", veth: "cali109bbe95aec", tunl: "10.244.56.192" },
    "webapp-01": { name: "webapp-01", ip: "10.244.126.193", node: "worker-node-01", nodeIp: "10.0.0.131", mac: "00:0c:29:26:f8:d0", veth: "cali3d33ba4f007", tunl: "10.244.126.192" },
    "hello-guaranteed": { name: "hello-app-guaranteed", ip: "10.244.126.194", node: "worker-node-01", nodeIp: "10.0.0.131", mac: "00:0c:29:26:f8:d0", veth: "calia84d170418c", tunl: "10.244.126.192" },
    "hello-burstable": { name: "hello-app-burstable", ip: "10.244.2.129", node: "worker-node-02", nodeIp: "10.0.0.132", mac: "00:0c:29:b2:c2:43", veth: "calic00499839c1", tunl: "10.244.2.128" },
    "hello-besteffort": { name: "hello-app-besteffort", ip: "10.244.2.130", node: "worker-node-02", nodeIp: "10.0.0.132", mac: "00:0c:29:b2:c2:43", veth: "calie9fbdfeece7", tunl: "10.244.2.128" }
  };

  let srcId = "webapp-01";
  let dstId = "hello-burstable";
  let clickToggle = true;

  const srcSelect = document.getElementById("srcSelect");
  const dstSelect = document.getElementById("dstSelect");

  Object.entries(endpoints).forEach(([id, ep]) => {
    srcSelect.add(new Option(`${ep.name} (${ep.ip})`, id));
    dstSelect.add(new Option(`${ep.name} (${ep.ip})`, id));
  });

  function renderSimulation() {
    srcSelect.value = srcId;
    dstSelect.value = dstId;

    document.querySelectorAll(".endpoint-card").forEach(card => {
      card.classList.remove("is-source", "is-dest");
      const oldTag = card.querySelector(".role-tag");
      if (oldTag) oldTag.remove();
      const id = card.dataset.ep;
      if (id === srcId) {
        card.classList.add("is-source");
        card.insertAdjacentHTML("beforeend", `<span class="role-tag tag-src">Source</span>`);
      } else if (id === dstId) {
        card.classList.add("is-dest");
        card.insertAdjacentHTML("beforeend", `<span class="role-tag tag-dst">Destination</span>`);
      }
    });

    const s = endpoints[srcId];
    const d = endpoints[dstId];
    const isNorthSouth = srcId === "external" || dstId === "external";
    const sameNode = s.node === d.node;

    const badge = document.getElementById("flowModeBadge");
    const wire = document.getElementById("activeWire");
    const wireLabel = document.getElementById("wireLabel");

    if (isNorthSouth) {
      badge.textContent = "North-South Flow (External Ingress / NodePort :30080)";
      wire.setAttribute("stroke", "#f59e0b");
      wireLabel.textContent = `North-South NAT + Transit: ${s.ip} ➔ ${d.nodeIp}:30080 ➔ ${d.ip}`;
    } else if (sameNode) {
      badge.textContent = `Intra-Node Local Bridge (${s.node})`;
      wire.setAttribute("stroke", "#2dd4bf");
      wireLabel.textContent = `Local Host Routing on ${s.node}: ${s.veth} ➔ ${d.veth} (No IPIP Tunnel)`;
    } else {
      badge.textContent = "East-West Flow (Cross-Node Calico IPIP)";
      wire.setAttribute("stroke", "#00d4ff");
      wireLabel.textContent = `Calico IPIP Encapsulation: ${s.nodeIp} (ens160) ➔ ${d.nodeIp} (ens160) [IP Proto 4]`;
    }

    const steps = isNorthSouth ? [
      `1. Client (${s.ip}) sends TCP SYN to NodePort ${d.nodeIp}:30080.`,
      `2. kube-proxy iptables/nftables performs DNAT to Pod IP ${d.ip} and SNAT (MASQUERADE).`,
      `3. Packet traverses veth ${d.veth} (MTU 1480) into ${d.name}.`
    ] : sameNode ? [
      `1. ${s.name} (${s.ip}) transmits frame via eth0 -> host veth ${s.veth}.`,
      `2. ${s.node} kernel routes directly to local veth ${d.veth} without tunl0 encapsulation.`,
      `3. ${d.name} (${d.ip}) receives packet at full 1480 MTU.`
    ] : [
      `1. ${s.name} (${s.ip}) sends packet out eth0 (MTU 1480) to ${s.veth} on ${s.node}.`,
      `2. ${s.node} routes via tunl0 (${s.tunl}), adding 20B Outer IPv4 Header (${s.nodeIp} -> ${d.nodeIp}, Proto 4).`,
      `3. Frame crosses 10.0.0.0/24 underlay via ens160 (${s.mac} -> ${d.mac}).`,
      `4. ${d.node} decapsulates IPIP on tunl0 (${d.tunl}) and delivers via ${d.veth} to ${d.name} (${d.ip}).`
    ];

    document.getElementById("traceSteps").innerHTML = steps.map(st => `<div class="step-item">${st}</div>`).join("");
    document.getElementById("headerView").innerHTML = `
      <div class="header-layer layer-l2"><strong>L2 Ethernet (Underlay):</strong> Src MAC <code>${s.mac}</code> ➔ Dst MAC <code>${d.mac}</code></div>
      ${(!sameNode && !isNorthSouth) ? `<div class="header-layer layer-outer"><strong>Outer IPv4 (20B • IPIP Proto 4):</strong> Src <code>${s.nodeIp}</code> ➔ Dst <code>${d.nodeIp}</code> (Wire MTU 1500)</div>` : ""}
      <div class="header-layer layer-inner"><strong>Inner IPv4 (Overlay MTU 1480):</strong> Src <code>${s.ip}</code> ➔ Dst <code>${d.ip}</code></div>
    `;
  }

  document.querySelectorAll(".endpoint-card").forEach(card => {
    card.addEventListener("click", () => {
      const clicked = card.dataset.ep;
      if (clickToggle) {
        if (clicked !== dstId) srcId = clicked;
      } else {
        if (clicked !== srcId) dstId = clicked;
      }
      clickToggle = !clickToggle;
      renderSimulation();
    });
  });

  document.querySelectorAll(".node-card").forEach(nodeCard => {
    nodeCard.addEventListener("click", (e) => {
      if (e.target.closest(".endpoint-card")) return;
      const nodeName = nodeCard.dataset.node;
      document.getElementById("inspectorView").innerHTML = `
        <strong>Selected Host:</strong> <code>${nodeName}</code><br/>
        <strong>Overlay CIDR Mode:</strong> Calico IPIP (<code>tunl0</code> MTU <code>1480</code>)<br/>
        <strong>Underlay NIC:</strong> <code>ens160</code> (MTU <code>1500</code>, Broadcast <code>10.0.0.255</code>)<br/>
        <strong>Encapsulation Overhead:</strong> 20 bytes outer IPv4 header (<code>IP Protocol 4</code>).
      `;
    });
  });

  srcSelect.addEventListener("change", (e) => { srcId = e.target.value; renderSimulation(); });
  dstSelect.addEventListener("change", (e) => { dstId = e.target.value; renderSimulation(); });
  document.getElementById("swapBtn").addEventListener("click", () => {
    [srcId, dstId] = [dstId, srcId];
    renderSimulation();
  });

  renderSimulation();
</script>
</body>
</html>
```
