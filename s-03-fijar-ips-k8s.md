## script que fija las ip del cluster de proyecto

```bash
#!/usr/bin/env bash
set -euo pipefail

NET="kubernetes-net"

# Formato: "MAC NOMBRE IP"
HOSTS=(
  "52:54:00:a8:53:22 pmaster  172.27.202.239"
  "52:54:00:fb:7f:7a pworker1 172.27.69.93"
  "52:54:00:b9:89:d3 pworker2 172.27.231.133"
  "52:54:00:24:b2:7b pworker3 172.27.15.141"
)

for entry in "${HOSTS[@]}"; do
  read -r mac name ip <<< "$entry"
  echo "Fijando reserva para $name ($mac -> $ip) en $NET..."
  virsh net-update "$NET" add ip-dhcp-host \
    "<host mac='$mac' name='$name' ip='$ip'/>" \
    --live --config
done

echo -e "\nReservas configuradas en $NET:"
virsh net-dumpxml "$NET" | grep "<host "
```
