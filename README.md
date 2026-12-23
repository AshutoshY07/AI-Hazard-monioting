<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:ef4444&height=210&section=header&text=AI%203D-Grid%20Silo%20Monitor&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=IoT%20%C2%B7%20ESP-NOW%20%C2%B7%203D%20Spatial%20Flood-Fill%20%C2%B7%20Laravel%20Risk%20Engine&descAlignY=62&descSize=16" width="100%" alt="AI 3D-Grid Silo Monitor Banner" />

  <p>
    <img src="https://img.shields.io/badge/3D%20Grid-4x4x4%20(64%20Nodes)-0EA5E9?style=for-the-badge" alt="4x4x4 Grid" />
    <img src="https://img.shields.io/badge/Latency-%3C10ms%20ESP--NOW-10B981?style=for-the-badge" alt="Sub-10ms Latency" />
    <img src="https://img.shields.io/badge/Prototype%20Cost-~%E2%82%B940K-F59E0B?style=for-the-badge" alt="Prototype Cost" />
    <img src="https://img.shields.io/badge/Status-Active-22C55E?style=for-the-badge" alt="Status Active" />
  </p>

  <p>
    <strong>An IoT and AI-based hazard monitoring system</strong> that detects localized heat and gas anomalies inside grain silos using ESP32 sensor nodes, ultra-low-latency ESP-NOW telemetry, and a Laravel 3D spatial risk engine.
  </p>
</div>

---

## 🛠️ Tech Stack & Project Arsenal

### 🔴 IoT Hardware & Embedded Firmware
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![ESP-NOW](https://img.shields.io/badge/ESP--NOW-1E293B?style=for-the-badge)
![Telemetry Gateway](https://img.shields.io/badge/Telemetry%20Gateway-DC2626?style=for-the-badge)

### 🟣 AI Risk Engine & Spatial Logic
![3D Coordinate Grid](https://img.shields.io/badge/4x4x4%203D%20Grid-7C3AED?style=for-the-badge)
![Digital Twin](https://img.shields.io/badge/Digital%20Twin-8B5CF6?style=for-the-badge)
![3D Flood-Fill](https://img.shields.io/badge/3D%20Spatial%20Flood--Fill-9333EA?style=for-the-badge)
![Cluster Ranking](https://img.shields.io/badge/Hazard%20Cluster%20Ranking-6D28D9?style=for-the-badge)

### 🌐 Backend & APIs
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST%20APIs-0284C7?style=for-the-badge)
![Composer](https://img.shields.io/badge/Composer-885630?style=for-the-badge&logo=composer&logoColor=white)

### 🎨 Frontend & Dashboard
![Blade](https://img.shields.io/badge/Blade%20Templates-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Laravel Mix](https://img.shields.io/badge/Laravel%20Mix-8DD6F9?style=for-the-badge&logo=webpack&logoColor=black)

### 🗄️ Database, Containers & Testing
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![PHPUnit](https://img.shields.io/badge/PHPUnit-3C9CD7?style=for-the-badge&logo=php&logoColor=white)

---

## 🧭 System Architecture

```mermaid
flowchart LR
    A["📡 ESP32 Sensor Nodes<br/>(Heat & Gas Telemetry)"] -->|"ESP-NOW (<10ms)"| B["🔀 ESP32 Gateway Node"]
    B -->|"HTTP / REST API"| C["⚙️ Laravel Backend"]
    C --> D["🧠 RiskAnalysisService<br/>(4x4x4 3D Flood-Fill)"]
    D --> E[("🗄️ MySQL Database")]
    D --> F["📊 Live Hazard Dashboard<br/>(SAFE / WARNING / CRITICAL)"]
```

---

## 🧠 Core Architecture & AI Risk Engine

Located in `app/Services/RiskAnalysisService.php`, the analysis pipeline transforms raw silo telemetry into ranked 3D hazard zones:

| Module / Method | Responsibility | Technical Detail |
| :--- | :--- | :--- |
| **3D Coordinate Grid** | Spatial silo representation | Models a `4 × 4 × 4` (**64-point**) coordinate grid `(X, Y, Z)` for localized tracking |
| `generateVirtualGrid()` | Digital twin reconstruction | Maps incoming ESP-NOW gateway telemetry into a 64-node virtual state matrix |
| `findClusters()` | Hot-zone grouping | Runs a **3D Spatial Flood-Fill** across 6 orthogonal neighbors (`X±1`, `Y±1`, `Z±1`) |
| `rankClusters()` | Severity classification | Scores each cluster and flags states as `SAFE`, `WARNING`, or `CRITICAL` |

> **Risk Scoring Formula:**
> `Score = (Cluster Size × 5) + (Heat Intensity × 2)`

---

## 💰 Cost Comparison

| Parameter | This System (Prototype) | Industrial SCADA & Thermo-Cable |
| :--- | :--- | :--- |
| **Estimated Cost** | **~₹40,000** | ₹5,00,000+ |
| **Wireless Latency** | **< 10 ms** (ESP-NOW) | Wired / Proprietary RF |
| **Spatial Detection** | **3D 64-Node Flood-Fill Clustering** | Point-based threshold alerts |
| **Deployment** | Lightweight Laravel + Docker stack | Heavy proprietary hardware & licensing |

---

## 🚀 Run Locally After Cloning

```bash
# 1. Clone the repository
git clone [https://github.com/AshutoshY07/AI-Hazard-monioting.git](https://github.com/AshutoshY07/AI-Hazard-monioting.git)
cd AI-Hazard-monioting

# 2. Install PHP & Frontend dependencies
composer install
npm install && npm run dev

# 3. Configure environment & database
cp .env.example .env
php artisan key:generate
php artisan migrate

# 4. Start the local server
php artisan serve
```

<details>
<summary>🐳 <strong>Or run with Docker Compose</strong></summary>

```bash
docker-compose up -d --build
```

</details>

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:ef4444&height=110&section=footer" width="100%" alt="Footer Wave" />
</div>
