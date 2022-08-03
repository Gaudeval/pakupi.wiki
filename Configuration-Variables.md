# Setup Configuration Variables

Defaults are defined in [group_vars/all.yaml](https://github.com/Gaudeval/pakupi/blob/main/group_vars/all.yaml)

| Variable | Comment | Default |
| --- | --- | --- |
| `pakupi_domain` | Cluster domain name (str) | `"pakupi.local"` |
| `pakupi_network` | IP Network address for all hosts' communication | `"192.168.64.0"` |
| `pakupi_network_mask` | IP Network mask for all hosts' communication | `"255.255.255.0"` |
| `pakupi_dhcp_range` | Dictionary capturing the automatic DHCP IP address range | `{ "begin": "192.168.64.64", "end": "192.168.64.127" }` |
| `pakupi_dhcp_dns` | List of IP addresses of the DHCP-provided DNS servers | `["8.8.8.8", "8.8.4.4"]` |
| `pakupi_dhcp_gateway` | *TODO* IP address of the DHCP-provided gateway|  N.A. |
| `pakupi_nis_domain` | Domain name for NIS (str) | `"nis.pakupi.local"` |
| `pakupi_slurm_partitions` | List of Ansible groups mapped to Slurm partitions | `["mocha-worker"]` |
| `pakupi_nfs_export` | Path to shared directory on Controller | `"/exports/pakupi"` |
| `pakupi_nfs_import` | Path to shared directory on Workers | `"/shared/pakupi"` |