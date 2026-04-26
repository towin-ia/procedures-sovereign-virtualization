# Stateful VM Transition Between Hosts
## NAS-mediated synchronization of SQL, vector store and chat history

> **Pattern designed and operated during 2025–2026 to allow a single logical
> service (LLM agent) to migrate between hosts of different capacity using
> shared NAS storage as the bridge. Released as community reference;
> primary stack now uses Proxmox live migration where possible.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

---

## Overview

This pattern solves a specific operational problem we faced during 2025–2026:

> A logical service (LLM agent) can run on multiple physical hosts of
> different GPU capacity. The service has stateful local data — SQL, vector
> embeddings, chat history — that must follow the service when it moves to
> a different host running a different model quantization.

The classic approach (live migration) was unavailable because:

- Hosts had **different GPU types** (NVIDIA workstation vs AMD workstation
  vs consumer NVIDIA), so the model binaries differed
- Some VMs ran **different model quantizations** (Q8 vs Q4) suited to the
  destination host's VRAM
- The hypervisor (ESXi 8) does not support live migration of VMs with PCI
  passthrough (the GPU)

So we built a **manual transition pattern** that uses the NAS as a bridge:

```
VM-A (HOST_high)   →    NAS sync   →    VM-B (HOST_low)
SQL local       →  mysqldump    →  mysql import      →  SQL local
RAG local       →  snapshot     →  restore           →  RAG local
WebUI state     →  rsync        →  rsync             →  WebUI state
```

The pattern is genuinely useful for any service that:

- Has local stateful storage
- Cannot use live migration
- Needs to move between hosts of different capacity
- Tolerates a 5–10 minute service downtime during transition

---

## When to Use This Pattern

**Good fit:**

- LLM agents with vector stores and SQL state
- Stateful microservices using SQLite/MariaDB
- AI development environments where different machines have different GPUs
- Any service running in a VM with PCI passthrough that you need to
  relocate

**Bad fit:**

- Services that tolerate live migration (just use that)
- Stateless services (just spawn a new container/VM)
- Services with sub-minute downtime requirements (use HA clustering)
- Services with state larger than a few GB (use shared block storage)

---

## Pattern Components

### NAS structure

The NAS hosts a sync directory per logical service:

```
<NAS_share>/services/<service-name>/sync/
    ├── sql/        # mysqldump output
    ├── rag/        # vector store snapshots (Qdrant, Chroma, Weaviate, etc.)
    ├── webui/      # frontend state (SQLite + uploads)
    ├── ollama/     # model server config
    └── last_sync.log
```

Each service has its own folder. No data mixing between services.

### Network considerations

If the NAS has multiple physical NICs and supports VLAN/multi-LAN binding,
segment the sync traffic so it does not compete with workload traffic. We
used a 10 GbE NIC dedicated to high-volume sync paths (large model file
syncs), and 1 GbE for everything else.

Without segmentation, syncing a 50 GB vector store can starve workload
network for 10+ minutes.

---

## Pre-Shutdown Script

The script runs **on the source VM** before it is shut down. It exports
local state to the NAS.

```bash
#!/bin/bash
# pre_shutdown.sh — sync local state to NAS before shutting down VM
# Usage: ./pre_shutdown.sh <service-name>

SERVICE=${1:?"Usage: $0 SERVICE_NAME"}
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
NAS_BASE=/mnt/nas_sync
NAS_PATH="//<nas-host>/<share>/services/$SERVICE/sync"
LOG=/var/log/service_sync.log
ERRORS=0

echo "[$TIMESTAMP] PRE-SHUTDOWN $SERVICE: starting sync" >> $LOG

# --- Mount NAS ---
sudo mkdir -p $NAS_BASE
mountpoint -q $NAS_BASE || sudo mount -t cifs "$NAS_PATH" $NAS_BASE \
    -o username=<sync-user>,password=<credential>,file_mode=0777,dir_mode=0777

if ! mountpoint -q $NAS_BASE; then
    echo "[$TIMESTAMP] ERROR: could not mount NAS" >> $LOG
    exit 1
fi

# --- 1. SQL (MariaDB / MySQL) ---
if systemctl is-active --quiet mariadb 2>/dev/null; then
    echo "[$TIMESTAMP] Exporting SQL..." >> $LOG
    mkdir -p $NAS_BASE/sql
    mysqldump -u root --all-databases --single-transaction \
        > $NAS_BASE/sql/${SERVICE}_sql_latest.sql 2>> $LOG
    if [ $? -ne 0 ]; then
        echo "[$TIMESTAMP] ERROR: mysqldump failed" >> $LOG
        ERRORS=$((ERRORS+1))
    else
        # Dated copy for history
        cp $NAS_BASE/sql/${SERVICE}_sql_latest.sql \
           $NAS_BASE/sql/${SERVICE}_sql_$TIMESTAMP.sql
        # Keep only the most recent 10 dated copies
        ls -t $NAS_BASE/sql/${SERVICE}_sql_2*.sql 2>/dev/null \
            | tail -n +11 | xargs -r rm -f
        echo "[$TIMESTAMP] SQL exported OK" >> $LOG
    fi
fi

# --- 2. Vector store (Qdrant example) ---
if curl -s http://localhost:6333/healthz > /dev/null 2>&1; then
    echo "[$TIMESTAMP] Snapshotting vector store..." >> $LOG
    mkdir -p $NAS_BASE/rag
    SNAP=$(curl -s -X POST http://localhost:6333/snapshots | jq -r '.result.name // empty')
    if [ -n "$SNAP" ]; then
        curl -s "http://localhost:6333/snapshots/$SNAP" \
            -o $NAS_BASE/rag/${SERVICE}_rag_latest.snapshot
        cp $NAS_BASE/rag/${SERVICE}_rag_latest.snapshot \
           $NAS_BASE/rag/${SERVICE}_rag_$TIMESTAMP.snapshot
        ls -t $NAS_BASE/rag/${SERVICE}_rag_2*.snapshot 2>/dev/null \
            | tail -n +6 | xargs -r rm -f
        echo "[$TIMESTAMP] RAG snapshot OK: $SNAP" >> $LOG
    else
        echo "[$TIMESTAMP] ERROR: vector store snapshot failed" >> $LOG
        ERRORS=$((ERRORS+1))
    fi
fi

# --- 3. WebUI / frontend state ---
WEBUI_DATA=$(find /home -path '*/open-webui/data' -type d 2>/dev/null | head -1)
if [ -d "$WEBUI_DATA" ]; then
    echo "[$TIMESTAMP] Syncing WebUI state..." >> $LOG
    mkdir -p $NAS_BASE/webui
    rsync -av --delete "$WEBUI_DATA/" $NAS_BASE/webui/ 2>> $LOG
    if [ $? -ne 0 ]; then
        echo "[$TIMESTAMP] ERROR: WebUI rsync failed" >> $LOG
        ERRORS=$((ERRORS+1))
    else
        echo "[$TIMESTAMP] WebUI state synced OK" >> $LOG
    fi
fi

# --- 4. Model server configs (e.g. Ollama Modelfiles) ---
mkdir -p $NAS_BASE/ollama
cp ~/.ollama/Modelfile* $NAS_BASE/ollama/ 2>/dev/null
docker cp ollama:/root/.ollama/models/manifests $NAS_BASE/ollama/ 2>/dev/null

# --- Result ---
echo "$TIMESTAMP" > $NAS_BASE/last_sync.log
echo "direction=EXPORT" >> $NAS_BASE/last_sync.log
echo "errors=$ERRORS" >> $NAS_BASE/last_sync.log

if [ $ERRORS -eq 0 ]; then
    echo "[$TIMESTAMP] PRE-SHUTDOWN $SERVICE: SYNC COMPLETE OK" >> $LOG
else
    echo "[$TIMESTAMP] PRE-SHUTDOWN $SERVICE: SYNC WITH $ERRORS ERRORS" >> $LOG
fi

sudo umount $NAS_BASE
echo "Sync complete. Errors: $ERRORS. Safe to shutdown."
```

---

## Post-Startup Script

The script runs **on the destination VM** after it boots. It imports state
from the NAS.

```bash
#!/bin/bash
# post_startup.sh — import state from NAS after VM boot
# Usage: ./post_startup.sh <service-name>

SERVICE=${1:?"Usage: $0 SERVICE_NAME"}
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
NAS_BASE=/mnt/nas_sync
NAS_PATH="//<nas-host>/<share>/services/$SERVICE/sync"
LOG=/var/log/service_sync.log
ERRORS=0

echo "[$TIMESTAMP] POST-STARTUP $SERVICE: importing from NAS" >> $LOG

# --- Mount NAS ---
sudo mkdir -p $NAS_BASE
mountpoint -q $NAS_BASE || sudo mount -t cifs "$NAS_PATH" $NAS_BASE \
    -o username=<sync-user>,password=<credential>,file_mode=0777,dir_mode=0777

if ! mountpoint -q $NAS_BASE; then
    echo "[$TIMESTAMP] ERROR: could not mount NAS" >> $LOG
    exit 1
fi

# --- Verify there is data to import ---
if [ ! -f "$NAS_BASE/last_sync.log" ]; then
    echo "[$TIMESTAMP] WARN: no previous sync on NAS. First run?" >> $LOG
fi

# --- 1. SQL ---
SQL_FILE=$NAS_BASE/sql/${SERVICE}_sql_latest.sql
if [ -f "$SQL_FILE" ] && systemctl is-active --quiet mariadb 2>/dev/null; then
    echo "[$TIMESTAMP] Importing SQL..." >> $LOG
    mysql -u root < "$SQL_FILE" 2>> $LOG
    if [ $? -ne 0 ]; then
        echo "[$TIMESTAMP] ERROR: mysql import failed" >> $LOG
        ERRORS=$((ERRORS+1))
    else
        echo "[$TIMESTAMP] SQL imported OK" >> $LOG
    fi
fi

# --- 2. Vector store ---
RAG_FILE=$NAS_BASE/rag/${SERVICE}_rag_latest.snapshot
if [ -f "$RAG_FILE" ] && curl -s http://localhost:6333/healthz > /dev/null 2>&1; then
    echo "[$TIMESTAMP] Restoring vector store..." >> $LOG
    curl -s -X POST http://localhost:6333/snapshots/upload \
        -H 'Content-Type: multipart/form-data' \
        -F "snapshot=@$RAG_FILE" 2>> $LOG
    if [ $? -ne 0 ]; then
        echo "[$TIMESTAMP] ERROR: vector store restore failed" >> $LOG
        ERRORS=$((ERRORS+1))
    else
        echo "[$TIMESTAMP] Vector store restored OK" >> $LOG
    fi
fi

# --- 3. WebUI ---
WEBUI_DATA=$(find /home -path '*/open-webui/data' -type d 2>/dev/null | head -1)
if [ -d "$NAS_BASE/webui" ] && [ -n "$WEBUI_DATA" ]; then
    echo "[$TIMESTAMP] Restoring WebUI state..." >> $LOG
    docker stop open-webui 2>/dev/null
    rsync -av --delete $NAS_BASE/webui/ "$WEBUI_DATA/" 2>> $LOG
    docker start open-webui 2>/dev/null
    echo "[$TIMESTAMP] WebUI state restored OK" >> $LOG
fi

# --- Result ---
echo "$TIMESTAMP" > $NAS_BASE/last_sync.log
echo "direction=IMPORT" >> $NAS_BASE/last_sync.log
echo "errors=$ERRORS" >> $NAS_BASE/last_sync.log

if [ $ERRORS -eq 0 ]; then
    echo "[$TIMESTAMP] POST-STARTUP $SERVICE: IMPORT COMPLETE OK" >> $LOG
else
    echo "[$TIMESTAMP] POST-STARTUP $SERVICE: IMPORT WITH $ERRORS ERRORS" >> $LOG
fi

sudo umount $NAS_BASE
echo "Import complete. Errors: $ERRORS. Service ready."
```

---

## Transition Procedure

### Step-by-step

1. **Notify users** that the service will be offline for 5–10 minutes
2. **SSH to the source VM:**
   ```
   ./pre_shutdown.sh <service-name>
   ```
3. **Verify** output says `SYNC COMPLETE OK` and 0 errors
4. **Shut down the source VM:**
   ```
   sudo shutdown -h now
   ```
5. **Power on the destination VM** from the hypervisor management UI
6. **SSH to the destination VM:**
   ```
   ./post_startup.sh <service-name>
   ```
7. **Verify** output says `IMPORT COMPLETE OK` and 0 errors
8. **Smoke test:** ask the service something it should remember from
   previous interactions — verify state was preserved
9. **Notify users** that the service is back online

**Total transition time:** 5–10 minutes depending on dataset size and
network speed.

---

## Operational Tips

### Trade-off: data freshness vs sync time

The scripts as written do a **full** dump every time. For large vector
stores (>10 GB), consider:

- **Incremental sync** with `rsync --delete` for the WebUI directory
  (already done)
- **Differential SQL backups** if your engine supports them (PostgreSQL's
  WAL shipping, MariaDB binlog replication)
- **Continuous Qdrant snapshots** rather than on-shutdown only

### Conflict avoidance

The pattern assumes the service is **never running on both hosts at the
same time**. There is no conflict resolution. If both VMs are running and
syncing, the second to write to NAS wins.

A simple guard: a lock file on the NAS (`<service>/sync/.active`) that
records which host/VM currently owns the service. Any post-startup script
checks the lock and refuses to start if the lock is held by a different
host that is still alive.

### Audit trail

The dated copies in `sql/` and `rag/` directories are not just for sync —
they are an audit trail. With 10 SQL snapshots kept, you have point-in-time
recovery for the last ~2 weeks (assuming a transition every other day).

### Future automation

The pattern can be automated:

- A controller agent detects load or capacity needs
- It runs `pre_shutdown.sh` on the source VM via SSH
- It calls the hypervisor API to power off the source and power on the
  destination
- It runs `post_startup.sh` on the destination VM
- It logs the transition

This is the direction we evolved toward — the manual procedure works fine
for 1–2 transitions per week. For higher cadence, automate.

---

## Migration to Proxmox

When migrating to Proxmox VE, much of this pattern becomes unnecessary:

- **Proxmox supports live migration** for VMs without PCI passthrough,
  including stateful workloads
- For VMs with PCI passthrough, the same pattern applies (no live migration
  available)
- The scripts work unchanged on Proxmox — they are guest-side, hypervisor-
  agnostic

The pattern remains useful for any cross-host service movement that
crosses GPU types or model variants.

---

## Disclaimer

This pattern was designed and operated during 2025–2026 in our environment.
The exact components (MariaDB, Qdrant, OpenWebUI) reflect our stack but
the pattern generalizes to any service with similar local state.

The scripts are provided as functional templates; production deployments
should add proper credential management (no inline passwords), error
handling beyond what is shown, and integration with your monitoring stack.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
