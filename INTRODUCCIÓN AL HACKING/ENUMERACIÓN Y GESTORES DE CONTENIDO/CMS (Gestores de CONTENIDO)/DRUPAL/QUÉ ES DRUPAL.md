Drupal es un CMS de codigo abierto escrito en PHP basado en una base de datos... Generalmente esta base de datos es MySQL, PostrgreSQL, MariaDB o SQlite.

En DRupal podemos encontrar diferentes vulneravilidades. De las más famosas podemos encontrar las:

🔥 1. CVE-2014-3704 – Drupalgeddon 1

Año: 2014
Impacto: RCE (Remote Code Execution).

Detalle: Fallo en el sistema de manejo de SQLi de Drupal 7 que permitía ejecutar consultas SQL maliciosas sin autenticación.

Gravedad: 10/10 CVSS.

Nota: Permitía a un atacante tomar control total del sitio. Se hizo tan famoso que lo bautizaron como Drupalgeddon.

🔥 2. CVE-2018-7600 – Drupalgeddon 2

Año: 2018

Impacto: RCE.

Detalle: Permite a un atacante ejecutar código PHP arbitrario aprovechando la forma en que Drupal procesa formularios (render API).

Gravedad: 9.8 CVSS.

Nota: Afectaba a Drupal 7.x y 8.x, súper crítico porque era sin autenticación.


### ENUMERACIÓN DE DRUPAL

Para enumerar Drupal podemos usar:

![[Pasted image 20250918144118.png]]

Droopescan 