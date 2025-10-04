
---
- Tags: #bash #explotación #script #bashscripting
----
#### Escaneo de puertos bash por TCP
Util para puertos de equipos internos.
```bash

#!/bin/bash


for port in $(seq 1 6535); do
    timeout 1 bash -c "(echo '' > /dev/tcp/172.19.0.1/$port) 2>/dev/null && echo '[+] $port Puerto abierto'" &
done; wait
```