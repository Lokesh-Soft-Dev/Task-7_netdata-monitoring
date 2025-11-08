# Task 7: System Monitoring with Netdata

## 📋 Task Overview
**Task 7:** Monitor System Resources Using Netdata
- **Objective:** Install Netdata and visualize system performance metrics
- **Tools:** Netdata, Docker
- **Repository:** `Task-7_netdata-monitoring`

## 🚀 Quick Start
```bash
# Run Netdata container
docker run -d --name=netdata -p 19999:19999 netdata/netdata

# Access dashboard
http://localhost:19999