
---
- Tags : #Metasploit #framework #herramienta 
---

##### Qué es?

Es la interfaz principal en modo consola de Metasploit. Es básicamente como el panel de control, donde ubicamos vulnerabilidades, cargas, exploits, payloads etc.

----
##### CÓMO SE USA?

```bash
msfconsole
```

**Mostrar exploits y modulos**

(Dentro de msfconsole)

```bash
search <nombre>
```


**Ver módulos y auxiliares**
ejemplo:
```bash
search vsftpd

show exploits
show auxiliary
show payloads
```

**Elegir un modulo**
```bash
use <ruta_del_modulo>
```

