# homelab-infra

Ansible configuration for a two-server homelab: a hardened baseline on every host,
node_exporter metrics, Prometheus with alert rules, and a Grafana alerts dashboard.

## Hosts

| Host  | IP           | Role                                    |
|-------|--------------|-----------------------------------------|
| web01 | 192.168.1.6  | Monitoring server (Prometheus, Grafana) + node_exporter |
| web02 | 192.168.1.50 | node_exporter                           |

Ansible runs from **web01** as the normal user `web01`, and connects to both hosts over SSH using keys.

## What it does

| Role            | Hosts       | Purpose |
|-----------------|-------------|---------|
| `common`        | all         | Base packages, automatic security updates, sshd hardening (`PermitRootLogin no`, `MaxAuthTries 4`, `X11Forwarding no`) |
| `node_exporter` | all         | Installs node_exporter only if it is missing, then checks that port 9100 is listening |
| `monitoring`    | monitoring  | Generates `/etc/prometheus/prometheus.yml` from the inventory, installs alert rules, restarts Prometheus and waits until every target is up |
| `grafana`       | monitoring  | Provisions a Prometheus data source and the **Homelab alerts** dashboard |

## Layout

```
ansible.cfg              # inventory path, timeout = 60 (sudo is slow on web02)
inventory/hosts.yml      # hosts, users and the "monitoring" group
site.yml                 # runs all roles
roles/
  common/
  node_exporter/
  monitoring/
    files/host-alerts.yml        # Prometheus alert rules
    templates/prometheus.yml.j2  # scrape config built from the inventory
  grafana/
    files/homelab-alerts.json    # dashboard
.github/workflows/       # lint CI, runs on every pull request
```

## Usage

On web01, from `~/homelab-infra`:

```bash
git pull                                   # get the latest main
ansible all -m ping                        # both hosts should return "pong"
ansible-playbook site.yml -K --check --diff  # dry run, shows what would change
ansible-playbook site.yml -K               # apply
```

`-K` asks for the sudo password (`BECOME password:`). A second run should report
`changed=0`, because the playbook is idempotent.

## Alerts

Rules are in `roles/monitoring/files/host-alerts.yml`.

| Alert                   | Fires when                                   | Severity |
|-------------------------|----------------------------------------------|----------|
| `InstanceDown`          | A target can't be scraped for 2m             | critical |
| `FilesystemAlmostFull`  | Under 10% disk free for 5m                   | warning  |
| `FilesystemCritical`    | Under 2% disk free for 1m                    | critical |
| `FilesystemFillingUp`   | Predicted to be full within 4h               | warning  |
| `InodesAlmostExhausted` | Under 10% inodes free for 5m                 | warning  |
| `InodesCritical`        | Over 99% inodes used for 1m                  | critical |
| `FilesystemReadOnly`    | A filesystem was remounted read-only         | critical |
| `HighLoad`              | 5m load above 2x CPU count for 10m           | warning  |
| `ManyBlockedProcesses`  | More than 10 processes in D state for 5m     | warning  |
| `TooManyTcpConnections` | More than 500 established TCP connections    | warning  |
| `HostRebooted`          | Host booted less than 10 minutes ago         | info     |
| `KernelVersionMismatch` | Hosts run different kernels for 30m          | info     |

There is no Alertmanager yet, so alerts are not sent anywhere. You can view them here:

- Prometheus: http://192.168.1.6:9090/alerts
- Grafana: http://192.168.1.6:3000, then **Dashboards → Homelab → Homelab alerts**

## Testing alerts

Break things on **web02** on purpose and watch the dashboard. For disk tests, use a
loop-mounted test filesystem so the real disk is never filled:

```bash
sudo truncate -s 200M /var/tmp/lab.img && sudo mkfs.ext4 -q -N 2048 /var/tmp/lab.img
sudo mkdir -p /mnt/lab && sudo mount -o loop /var/tmp/lab.img /mnt/lab
```

| Test       | Trigger                                                   | Undo |
|------------|-----------------------------------------------------------|------|
| Host down  | `sudo systemctl stop node_exporter`                       | `sudo systemctl start node_exporter` |
| Disk full  | `sudo dd if=/dev/zero of=/mnt/lab/fill bs=1M`             | `sudo rm /mnt/lab/fill` |
| Inodes     | Create about 2100 empty files in `/mnt/lab`               | Delete them |
| Read-only  | `sudo mount -o remount,ro /mnt/lab`                       | `sudo mount -o remount,rw /mnt/lab` |
| High load  | `stress-ng --cpu 6 --timeout 15m`                         | Stops by itself |
| Reboot     | `sudo reboot`                                             | Clears after 10m |

Clean up with `sudo umount /mnt/lab && sudo rm /var/tmp/lab.img`. Don't run the
playbook during a test, because the "wait until every target is up" check will fail.

## Making changes

1. Create a branch from `main`, make the change and commit.
2. Open a pull request and wait for the lint CI to pass.
3. Squash and merge, then delete the branch.
4. On web01, run `git pull`, then a dry run, then the real run.

## Notes

- **Root can't log in over SSH.** Use `web01`/`web02` with `sudo`.
- **`prometheus.yml` is generated.** Manual edits on web01 are overwritten on the
  next run. Change the template or the inventory instead.
- **Adding a host:** add it under `all` in `inventory/hosts.yml` and run the
  playbook. It's added to Prometheus automatically.
- **Node metrics** use `job="node"` with `instance="web01"` / `"web02"`.
