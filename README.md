# Monitor System Resources Using Netdata

## Objective
Install Netdata using Docker and visualize system and application performance metrics such as CPU, memory, disk usage, and Docker container performance.

---

## Tools
- **Netdata** (Free, open-source monitoring tool)
- **Docker**

---

## Steps

### 1. Prerequisites
- Docker installed and running on your system.
- Check with:
```bash
docker --version
docker ps
```

---

### 2. Run Netdata via Docker
Run the following command to start Netdata with persistence and Docker metrics enabled:

```bash
docker run -d --name netdata   -p 19999:19999   --restart unless-stopped   -v netdata-lib:/var/lib/netdata   -v netdata-cache:/var/cache/netdata   -v /var/run/docker.sock:/var/run/docker.sock:ro   -v /proc:/host/proc:ro   -v /sys:/host/sys:ro   -v /etc/os-release:/host/etc/os-release:ro   --cap-add SYS_PTRACE --security-opt apparmor=unconfined   netdata/netdata
```

---

### 3. Verify the Container
```bash
docker ps --filter name=netdata
```
You should see `netdata` with `Up ...` and `0.0.0.0:19999->19999/tcp`.

---

### 4. Access the Dashboard
- On the same machine: **http://localhost:19999**
- On a remote server: **http://<server-ip>:19999** (allow port 19999 in firewall/security group)

---

### 5. Monitor Key Metrics
- **System Overview** → CPU, Load, Memory.
- **Memory** → RAM and Swap usage.
- **Disks** → I/O, utilization, latency.
- **Containers** → Per-container CPU, memory, and I/O stats.

---

### 6. Explore Alerts & Charts
- Click the **bell icon** (top-right) to see active alarms and history.

---

### 7. View Logs
**Container Logs**:
```bash
docker logs netdata
```

**Inside Container**:
```bash
docker exec -it netdata bash
ls /var/log/netdata
tail -n 100 /var/log/netdata/error.log
exit
```
> In Docker, most logs appear via `docker logs netdata` instead of `error.log`.

---

## Deliverables
Take screenshots of:
1. **CPU Overview** → `netdata_cpu.png`
2. **Memory Overview** → `netdata_memory.png`
3. **Disk Usage** → `netdata_disk.png`
4. **Docker Containers Stats** → `netdata_docker-containers.png`
5. **Alerts Page** → `netdata_alerts.png`

Store all screenshots in a folder named:
```
netdata_screenshots
```

---

## Stopping & Removing Netdata
```bash
docker stop netdata
docker rm netdata
```

---
