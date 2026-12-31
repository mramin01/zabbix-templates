# Zabbix Templates

Importable Zabbix 7.0 templates I use as a starting point for host and
website monitoring. Clean, minimal, and easy to tune.

## Templates

### `template-linux-basics.yaml` — Linux Basics

Requires the Zabbix agent (active checks) on the host.

| Item | Key | Trigger |
|------|-----|---------|
| CPU utilization | `system.cpu.util` | > 85% for 5m (Warning) |
| Memory utilization | `vm.memory.utilization` | > 90% for 5m (High) |
| Root filesystem used | `vfs.fs.size[/,pused]` | > 85% (High) |
| System load (1m) | `system.cpu.load[all,avg1]` | — |
| System uptime | `system.uptime` | < 10m → restarted (Info) |

### `template-website-check.yaml` — Website Check

Agentless HTTP check. Set the `{$WEBSITE.URL}` macro on each host.

| Item | Trigger |
|------|---------|
| Response code | <> 200 (High) |
| Response time | avg > 3s for 5m (Warning) |

## How to import

1. In the Zabbix frontend go to **Data collection → Templates**.
2. Click **Import** (top right) and choose the YAML file.
3. Keep the default rules (create new, update existing) and click **Import**.
4. Link the template to a host: **Data collection → Hosts →** your host →
   **Templates** tab → select the template → **Update**.
5. For the website template, set `{$WEBSITE.URL}` under the host's
   **Macros** tab.

## Tuning

Thresholds are intentionally plain values in the trigger expressions —
edit them per host or convert them to macros (e.g. `{$CPU.WARN}`) if you
manage many hosts with different limits.

## License

MIT — see [LICENSE](LICENSE).
