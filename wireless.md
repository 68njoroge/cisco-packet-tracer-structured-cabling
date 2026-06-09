##  Project Overview
The objective of this project was to scale out our corporate physical layer infrastructure to support a mobile workstation fleet. This involved deploying an enterprise-grade wireless footprint that integrates smart host endpoints (smartphones, corporate laptops) into the core routing domain while ensuring layer-7 reaching metrics are fully maintained.

### Key Infrastructure Components:
* **Wireless Management:** Lightweight Access Points (LAPs), centralized Wireless LAN Controller (WLC).
* **Endpoint Fleet:** Corporate Laptops, Local Smart Handsets (`Smartphone`).
* **Core Core Services:** Centralized Web Server (`Office-Web Server` hosting `office.srv`).

---

##  Implementation & Network Design
The infrastructure utilizes a centralized architecture where access points hand off control traffic to a master controller. This guarantees uniform policy enforcement across all active workspace zones.

* **Centralized Controller Setup:** Configured standard Service Set Identifiers (SSIDs), matching IP allocation pools, and enterprise/WPA security parameters on the `WLC`.
* **Access Point Handoff:** Placed a `LAP` inside the office workspace to broadcast the corporate network profile across physical workspace zones.
* **Endpoint Provisioning:** Equipped client hardware with operational wireless interface cards, matched the active SSID configuration, completed the security handshakes, and pulled dynamic leases from the local server.

---

##  Verification & Output Validation

To prove the architectural integrity of both the wireless distribution layer and the upstream wired backhaul, connectivity was verified through direct end-to-end interface diagnostics:

1. **Host Connectivity Verification:**
   Navigated to the wireless `Smartphone` endpoint interface on the workspace floor, initialized the native desktop **Web Browser**, and targeted the internal corporate domain address:
   ```http
   [http://office.srv/index.html](http://office.srv/index.html)
Result Matrix:
The HTTP handshake resolved successfully, returning the active index homepage "Office Web Server - Welcome to the Office. Opening doors to new opportunities." This confirms completely functional layer-1 wireless modulation through to layer-7 protocol delivery over the core distribution infrastructure.

💡 Key Learning Outcomes & Takeaways
WLC vs Autonomous Topologies: Mastered how centralized controllers direct lightweight access points to scale an enterprise network seamlessly compared to standalone, consumer-grade routers.
