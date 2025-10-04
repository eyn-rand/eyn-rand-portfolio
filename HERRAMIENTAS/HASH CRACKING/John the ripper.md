
---
- Tags: #Hashcracking #herramienta 
- ---

#### QUÉ ES?

John the Ripper (o simplemente **John**) es una herramienta de **crackeo de contraseñas**.
#### CÓMO SE USA?

```bash
john --format=raw-md5 --wordlist=/ruta/al/diccionario archivo_con_hash
```

**LISTAR FORMATOS**

```bash
john --list=formats
```

**BORRAR HISTORIAL**
```bash
rm ~/.john/john.pot
```

**MOSTRAR HASH**
```bash
john --show archivo_con_hash
```
