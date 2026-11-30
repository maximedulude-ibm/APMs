# Inventories

Place inventory declarations here after the AAP tier workspace is connected.

For example, `lab.yaml` could describe three hosts in one group:

```yaml
lab:
  name: "APM9999991_lab"
  hosts:
    demo-host-1:
      variables: "ansible_host: 192.0.2.10"
    demo-host-2:
      variables: "ansible_host: 192.0.2.11"
    demo-host-3:
      variables: "ansible_host: 192.0.2.12"
  groups:
    demo:
      hosts:
        - demo-host-1
        - demo-host-2
        - demo-host-3
```

Each key under `hosts` creates a separate AAP host. The names under
`groups.demo.hosts` must match those keys. Use real reachable addresses for
a live inventory. The APM folder's HCP workspace reads this YAML and creates
the inventory. The bootstrap workspace owns `APM9999991_inventory`,
available to job templates as `platform`.
