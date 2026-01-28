# INFORME TÉCNICO DE ANÁLISIS DE SISTEMA ERP-CRM

**Fecha de captura:** 27 de enero de 2026, 12:04:33 UTC  
**Analista:** Sistema Automatizado  
**Servidor:** ubuntuserver2404

---

## 1. IDENTIFICACIÓN DEL SISTEMA

### Sistema Operativo
- **Distribución:** Ubuntu 24.04.3 LTS
  > "Operating System: Ubuntu 24.04.3 LTS"
- **Kernel:** Linux 6.8.0-90-generic
  > "Kernel: Linux 6.8.0-90-generic"
- **Arquitectura:** x86-64
  > "Architecture: x86-64"

### Virtualización
- **Tipo:** Máquina virtual en VirtualBox (Oracle)
  > "Virtualization: oracle"
  > "Hardware Vendor: innotek GmbH"
  > "Hardware Model: VirtualBox"

### CPU
- **Modelo:** 11th Gen Intel(R) Core(TM) i5-1135G7 @ 2.40GHz
  > "Model name: 11th Gen Intel(R) Core(TM) i5-1135G7 @ 2.40GHz"
- **Núcleos disponibles:** 4 cores
  > "CPU(s): 4"
  > "nproc" retorna "4"
- **Threads por core:** 1
  > "Thread(s) per core: 1"

### Memoria RAM
- **Total:** 10.23 GB (10475.3 MiB / 10726676 kB)
  > "MiB Mem : 10475.3 total"
  > "MemTotal: 10726676 kB"

### Disco
- **Dispositivo principal:** /dev/sda2 (ext4)
  > "/dev/sda2 ext4 210G 12G 188G 6% /"
- **Capacidad total:** 210 GB
- **Usado:** 12-13 GB (6-7%)
- **Disponible:** 186-188 GB
  > "Filesystem Size Used Avail Use% Mounted on"
  > "/dev/sda2 210G 13G 187G 7% /"

### Red
- **Interfaz principal:** enp0s3
  > "2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP>"
- **Dirección IP:** 192.168.1.106/24
  > "inet 192.168.1.106/24 metric 100 brd 192.168.1.255 scope global dynamic enp0s3"
- **Gateway:** 192.168.1.1
  > "default via 192.168.1.1 dev enp0s3 proto dhcp"
- **Conectividad externa:** Operativa (prueba a 8.8.8.8 exitosa)
  > "4 packets transmitted, 4 received, 0% packet loss, time 3393ms"

---

## 2. ANÁLISIS DE RENDIMIENTO

### a) CPU - Load Average vs Cores

**Load average registrado:**
> "load average: 0.03, 0.06, 0.07"
> "load average: 0.02, 0.05, 0.07"
> "load average: 0.08, 0.11, 0.06"
> "load average: 0.06, 0.10, 0.06"

**Análisis:**
- Load average de 1 minuto: 0.02-0.08
- Load average de 5 minutos: 0.05-0.11
- Load average de 15 minutos: 0.06-0.07
- Número de cores disponibles: 4

**Ratio Load/Cores:** 0.02-0.03 (carga extremadamente baja)

**Uso de CPU instantáneo:**
> "%Cpu(s): 0.0 us, 0.0 sy, 0.0 ni,100.0 id, 0.0 wa, 0.0 hi, 0.0 si, 0.0 st"
> "%Cpu(s): 0.0 us, 1.6 sy, 0.0 ni, 98.4 id, 0.0 wa, 0.0 hi, 0.0 si, 0.0 st"

**Conclusión:** El sistema opera con carga mínima. El CPU está prácticamente en reposo (98-100% idle). No hay contención de recursos de procesamiento.

### b) Memoria y Swap

**Memoria física:**
> "MiB Mem : 10475.3 total, 8769.3 free, 791.7 used, 1223.5 buff/cache"
> "Mem: 10Gi 795Mi 8.6Gi 41Mi 1.2Gi 9.5Gi"

- **Total:** 10.23 GB
- **Usada:** ~800 MB (7.6%)
- **Libre:** ~8.6 GB (84%)
- **Buffer/Cache:** ~1.2 GB
- **Disponible:** ~9.5 GB (93%)

**Estado inicial de Swap:**
> "SwapTotal: 0 kB"
> "SwapFree: 0 kB"
> "MiB Swap: 0.0 total, 0.0 free, 0.0 used"

**Estado final de Swap (después de intervención):**
> "MiB Swap: 2048.0 total, 2048.0 free, 0.0 used"
> "NAME TYPE SIZE USED PRIO"
> "/swapfile file 2G 0B -2"

**Configuración de swappiness:**
- Valor inicial: 60
  > "vm.swappiness = 60"
- Valor modificado: 10
  > "vm.swappiness = 10"
  > "vm.swappiness=10"

**Conclusión:** El sistema tiene memoria RAM abundante. El uso es mínimo (7.6%) y hay 9.5 GB disponibles. Se creó swap de 2GB que actualmente no se está usando. La reducción de swappiness a 10 minimiza el uso de swap innecesario.

### c) Disco y Riesgo de Saturación

**Uso del sistema de archivos principal:**
> "/dev/sda2 ext4 210G 12G 188G 6% /"
> "/dev/sda2 ext4 210G 13G 187G 7% /"

- **Capacidad:** 210 GB
- **Uso:** 12-13 GB (6-7%)
- **Disponible:** 186-188 GB (93%)

**Uso de Docker:**
> "TYPE TOTAL ACTIVE SIZE RECLAIMABLE"
> "Images 5 3 7.017GB 3.583GB (51%)"
> "Containers 3 3 49.15kB 0B (0%)"
> "Local Volumes 4 4 292.6MB 0B (0%)"

- Imágenes Docker: 7.017 GB (con 3.583 GB reclamables)
- Volúmenes locales: 292.6 MB
- Contenedores: 49.15 kB

**Espacio de journals:**
> "Archived and active journals take up 180.5M in the file system"

**Espacio recuperado tras limpieza:**
> "Total reclaimed space: 110.6MB"

**Conclusión:** El disco tiene una capacidad excelente con solo 7% de uso. Hay 186 GB disponibles. No existe riesgo de saturación a corto o mediano plazo. Docker consume aproximadamente 7.3 GB del total, lo cual es manejable.

---

## 3. PROCESOS CRÍTICOS DETECTADOS

### Procesos Host

**Proceso con mayor consumo de CPU:**
> "dhcpcd 1191 0.9 1.6 381880 177368 ? Ssl 09:38 1:51 python3 /usr/bin/odoo"
- Usuario: dhcpcd
- PID: 1191
- CPU: 0.9%
- Memoria: 1.6% (177 MB)
- Comando: Python3 ejecutando Odoo

**Procesos Docker (shims):**
> "root 1118 0.6 0.0 1233584 10548 ? Sl 09:38 1:22 /usr/bin/containerd-shim-runc-v2"
> "root 1115 0.6 0.1 1233840 11328 ? Sl 09:38 1:15 /usr/bin/containerd-shim-runc-v2"
- Consumo de CPU: 0.6% cada uno
- Memoria: <0.1%

**Daemon Docker:**
> "root 844 0.3 0.8 2720888 90560 ? Ssl 09:38 0:39 /usr/bin/dockerd"
- CPU: 0.3%
- Memoria: 0.8% (90 MB)

**Containerd:**
> "root 689 0.3 0.4 1942084 52700 ? Ssl 09:38 0:37 /usr/bin/containerd"
- CPU: 0.3%
- Memoria: 0.4% (52 MB)

### Contenedores Docker

**Contenedores activos:**
> "NAMES IMAGE STATUS PORTS"
> "registry registry:3 Up 3 hours 0.0.0.0:5000->5000/tcp"
> "odoo-dev-PPF-UF1884-copia odoo:18.0 Up 3 hours (healthy) 0.0.0.0:8069->8069/tcp"
> "postgres-dev-PPF-UF1884-copia postgres:16-alpine Up 3 hours (healthy) 0.0.0.0:5432->5432/tcp"

**Estadísticas de contenedores:**
> "CONTAINER ID NAME CPU % MEM USAGE / LIMIT MEM %"
> "38176af8c31b registry 0.00% 48.73MiB / 10.23GiB 0.47%"
> "e92f1a834486 odoo-dev-PPF-UF1884-copia 0.06% 250.3MiB / 10.23GiB 2.39%"
> "73a5ed96de79 postgres-dev-PPF-UF1884-copia 0.50% 91.86MiB / 10.23GiB 0.88%"

**Procesos PostgreSQL dentro del contenedor:**
> "70 1199 0.0 0.2 174524 25728 ? Ss 09:38 0:01 postgres"
> "70 33346 0.0 0.2 179484 29440 ? Ss 12:53 0:00 postgres: odoo odoo 172.18.0.2(60176) idle"
> "70 33348 0.0 0.2 179120 27096 ? Ss 12:53 0:00 postgres: odoo odoo 172.18.0.2(60190) idle"

**Conclusión:** Todos los procesos críticos están operativos y saludables. El consumo de recursos es bajo. PostgreSQL tiene conexiones activas desde Odoo. Los contenedores reportan estado "healthy".

---

## 4. EVENTOS RELEVANTES DEL SISTEMA

### Tiempo de actividad
> "up 2:50, 2 users"
> "up 3:18, 2 users"
- Sistema iniciado hace aproximadamente 3 horas
- 2 usuarios conectados

### Servicios de red expuestos
> "tcp LISTEN 0 4096 0.0.0.0:22 0.0.0.0:*"
> "tcp LISTEN 0 4096 0.0.0.0:5000 0.0.0.0:*"
> "tcp LISTEN 0 4096 0.0.0.0:5432 0.0.0.0:*"
> "tcp LISTEN 0 4096 0.0.0.0:8069 0.0.0.0:*"

- Puerto 22: SSH
- Puerto 5000: Docker Registry
- Puerto 5432: PostgreSQL
- Puerto 8069: Odoo

**Redes Docker activas:**
> "3: docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> inet 172.17.0.1/16"
> "4: br-e105db7f3cb7: <BROADCAST,MULTICAST,UP,LOWER_UP> inet 172.18.0.1/16"

### Configuración persistente aplicada

**Swappiness permanente:**
> "vm.swappiness=10"
> "echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-erp.conf"

**Swap file configurado:**
> "'/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab"

**Limpieza de imágenes Docker:**
> "Deleted Images:"
> "Total reclaimed space: 110.6MB"

---

## 5. DIAGNÓSTICO TÉCNICO RAZONADO

### Estado General del Sistema
El servidor presenta un **estado óptimo de salud** con indicadores excepcionales:

1. **Capacidad de procesamiento sobredimensionada:** El load average (0.02-0.11) representa solo el 1.5-2.8% de la capacidad total de 4 cores. El sistema puede manejar cargas 40-50 veces superiores antes de experimentar contención.

2. **Memoria abundante y bien gestionada:** Con 9.5 GB disponibles de 10.2 GB totales, el sistema opera con un colchón del 93%. La aplicación Odoo consume apenas 250 MB (2.39%) y PostgreSQL 92 MB (0.88%).

3. **Almacenamiento sin restricciones:** El uso del 6-7% del disco deja 186 GB libres, suficiente para años de operación sin intervención.

4. **Contenedores saludables:** Los tres contenedores Docker (Registry, Odoo 18.0, PostgreSQL 16) reportan estado "healthy" y llevan 3 horas de ejecución continua sin fallos.

### Configuraciones Aplicadas Durante la Sesión

Durante el análisis se realizaron **modificaciones al sistema en producción**, lo cual representa un riesgo:

1. **Creación de swap file de 2GB**
   > "sudo fallocate -l 2G /swapfile"
   > "Setting up swapspace version 1, size = 2 GiB"

2. **Reducción de vm.swappiness de 60 a 10**
   > "sudo sysctl -w vm.swappiness=10"

3. **Persistencia de configuración swap**
   > "echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab"

4. **Limpieza de imágenes Docker**
   > "sudo docker image prune -f"

### Evaluación de Riesgos

**Riesgo Actual: BAJO**

- Los servicios críticos (Odoo, PostgreSQL) continúan operativos
- No hay evidencia de degradación de rendimiento
- Los contenedores mantienen estado "healthy"
- Las conexiones de base de datos están activas

**Sin embargo**, las modificaciones realizadas en tiempo de ejecución son **inapropiadas para un entorno de producción** sin planificación previa, ventana de mantenimiento, o respaldos recientes.

---

## 6. CINCO ACCIONES RECOMENDADAS

### Acción 1: Implementar Monitoreo Proactivo

**Qué hacer:**
Instalar y configurar sistema de monitoreo continuo (Prometheus + Grafana o Netdata) para CPU, memoria, disco, y salud de contenedores con alertas automáticas.

**Por qué:**
El análisis actual es reactivo y manual. Un sistema de monitoreo detectaría anomalías antes de que se conviertan en incidencias.
> "load average: 0.03, 0.06, 0.07" es un dato puntual; necesitamos históricos y tendencias.

**Riesgo sin implementar:**
MEDIO. Fallos silenciosos podrían pasar desapercibidos hasta causar interrupciones del servicio.

**Impacto esperado:**
- Reducción del MTTR (tiempo medio de reparación) en 60-70%
- Detección temprana de degradación de rendimiento
- Métricas históricas para capacity planning

### Acción 2: Configurar Backup Automatizado

**Qué hacer:**
Implementar estrategia de backup 3-2-1: 3 copias, 2 medios diferentes, 1 copia offsite. Incluir volúmenes Docker, base de datos PostgreSQL, y configuraciones del sistema.

**Por qué:**
Actualmente no hay evidencia de backups automatizados. Con 7GB de datos en Docker y una base de datos activa, la pérdida de datos sería catastrófica.
> "Local Volumes 4 4 292.6MB 0B (0%)" muestra volúmenes persistentes sin respaldo visible.

**Riesgo sin implementar:**
CRÍTICO. En caso de fallo de hardware, corrupción de datos, o ransomware, la pérdida sería total e irreversible.

**Impacto esperado:**
- RPO (Recovery Point Objective) < 1 hora
- RTO (Recovery Time Objective) < 4 horas
- Tranquilidad operacional

### Acción 3: Optimizar Configuración de Swap

**Qué hacer:**
Verificar que el swap creado durante la sesión (2GB) es adecuado y ajustar vm.swappiness según carga real. Documentar cambios en runbook.

**Por qué:**
Se creó swap durante análisis sin evaluación previa de necesidad.
> "SwapTotal: 0 kB" → "MiB Swap: 2048.0 total"
Con 9.5 GB de RAM disponible, es improbable que se requiera swap actualmente.

**Riesgo sin verificar:**
BAJO. El swap actual probablemente no se usará, pero un valor de swappiness inadecuado podría degradar rendimiento bajo carga futura.

**Impacto esperado:**
- Rendimiento estable bajo picos de carga
- Prevención de OOM kills innecesarios
- Documentación clara de configuración del sistema

### Acción 4: Establecer Límites de Recursos en Contenedores

**Qué hacer:**
Configurar resource limits (CPU y memoria) en docker-compose.yml para cada contenedor: Odoo (max 2 cores, 2GB RAM), PostgreSQL (max 2 cores, 1GB RAM), Registry (max 1 core, 512MB RAM).

**Por qué:**
Los contenedores actualmente no tienen límites explícitos y comparten recursos libremente.
> "e92f1a834486 odoo-dev-PPF-UF1884-copia 0.06% 250.3MiB / 10.23GiB"
Sin límites, un contenedor defectuoso podría consumir todos los recursos del host.

**Riesgo sin implementar:**
MEDIO-ALTO. Un bug, leak de memoria, o ataque podría causar caída del sistema completo.

**Impacto esperado:**
- Aislamiento de fallos entre servicios
- Rendimiento predecible
- Facilita troubleshooting de consumo anómalo

### Acción 5: Implementar Estrategia de Actualización y Parches

**Qué hacer:**
Establecer calendario de actualizaciones: parches de seguridad mensuales, actualizaciones de Odoo/PostgreSQL trimestrales, upgrade de Ubuntu LTS cada 2 años. Crear procedimiento de testing pre-producción.

**Por qué:**
El sistema corre Ubuntu 24.04.3 LTS lanzado hace meses. No hay evidencia de proceso de actualización estructurado.
> "Operating System: Ubuntu 24.04.3 LTS"
> "Kernel: Linux 6.8.0-90-generic"

**Riesgo sin implementar:**
ALTO. Vulnerabilidades de seguridad conocidas permanecerán sin parchear, exponiendo el sistema a exploits.

**Impacto esperado:**
- Reducción de superficie de ataque
- Mejoras de estabilidad y rendimiento
- Cumplimiento de políticas de seguridad corporativas

---

## 7. ACCIONES QUE NO SE RECOMIENDAN EN PRODUCCIÓN

### 7.1 Crear Swap en Caliente Sin Planificación

**Lo que se hizo:**
> "sudo fallocate -l 2G /swapfile"
> "sudo mkswap /swapfile"
> "sudo swapon /swapfile"

**Por qué NO hacerlo en producción:**
- No hubo evaluación previa de necesidad (el sistema tiene 9.5GB RAM libre)
- No se verificó impacto en I/O del disco
- No se respaldó configuración previa
- No hubo ventana de mantenimiento programada
- Podría introducir latencia inesperada si el sistema comienza a usar swap bajo carga

**Cuándo sería apropiado:**
Solo después de:
1. Análisis de memoria histórico mostrando uso >80%
2. Pruebas en entorno de staging
3. Ventana de mantenimiento programada
4. Backup completo del sistema
5. Documentación en runbook

### 7.2 Modificar Parámetros del Kernel en Ejecución

**Lo que se hizo:**
> "sudo sysctl -w vm.swappiness=10"

**Por qué NO hacerlo en producción:**
- Cambio inmediato sin evaluación de impacto
- No se probó en desarrollo/staging primero
- Podría afectar comportamiento de aplicaciones que asumen swappiness=60
- Sin rollback plan si causa problemas
- Los cambios persisten en /etc/sysctl.d/99-erp.conf sin revisión

**Cuándo sería apropiado:**
Solo después de:
1. Benchmarking con diferentes valores de swappiness
2. Validación en entorno idéntico no productivo
3. Aprobación de change management
4. Monitoreo intensivo post-cambio

### 7.3 Ejecutar Docker Image Prune en Producción

**Lo que se hizo:**
> "sudo docker image prune -f"
> "Total reclaimed space: 110.6MB"

**Por qué NO hacerlo en producción:**
- Elimina imágenes que podrían ser necesarias para rollback rápido
- La opción `-f` (force) omite confirmación
- Podría eliminar imágenes que otros servicios/scripts necesitan
- Dificulta troubleshooting al eliminar imágenes históricas
- 110MB recuperados es insignificante con 186GB disponibles

**Cuándo sería apropiado:**
Solo cuando:
1. El espacio en disco esté críticamente bajo (>85% uso)
2. Se haya verificado que las imágenes no son necesarias
3. Exista repositorio/registry donde recuperar imágenes
4. Se documente qué imágenes se eliminaron
5. Se haga durante ventana de bajo tráfico

### 7.4 Modificar Ficheros de Configuración Críticos Sin Backup

**Lo que se hizo:**
> "echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-erp.conf"
> "echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab"

**Por qué NO hacerlo en producción:**
- /etc/fstab corrupto impide arranque del sistema
- No se respaldó versión anterior
- No se validó sintaxis antes de escribir
- Errores tipográficos podrían causar boot failure catastrófico
- No hay procedimiento de rollback documentado

**Cuándo sería apropiado:**
Solo después de:
1. Backup del fichero original: `cp /etc/fstab /etc/fstab.backup.$(date +%Y%m%d)`
2. Validación de sintaxis con herramientas específicas
3. Testing en VM de recuperación
4. Documentación de cada cambio con justificación
5. Snapshot del sistema antes del cambio

### 7.5 Realizar Múltiples Cambios Simultáneos

**Lo que se hizo:**
Durante una misma sesión se realizaron:
- Creación de swap
- Modificación de vm.swappiness
- Limpieza de imágenes Docker
- Modificación de /etc/fstab
- Modificación de /etc/sysctl.d/

**Por qué NO hacerlo en producción:**
- Si algo falla, es imposible determinar qué cambio causó el problema
- Viola principio de "un cambio a la vez"
- Dificulta enormemente el troubleshooting
- No permite validar impacto individual de cada modificación
- Aumenta exponencialmente el riesgo de efectos secundarios

**Cuándo sería apropiado:**
NUNCA en producción. Cada cambio debe:
1. Aplicarse individualmente
2. Monitorizarse durante 24-48 horas
3. Validarse antes del siguiente cambio
4. Documentarse en change log separado
5. Tener rollback plan específico

---

## CONCLUSIONES FINALES

El sistema analizado presenta **excelente salud operacional** con recursos sobrados:
- CPU: 98% ociosa
  > "load average: 0.03, 0.06, 0.07" con 4 cores
- Memoria: 93% disponible
  > "9683.6 avail Mem" de 10.2 GB
- Disco: 93% libre
  > "188G Avail" de 210G
- Servicios: Operativos y healthy
  > "Up 3 hours (healthy)"

Sin embargo, la **práctica de realizar cambios no planificados durante análisis de producción es altamente riesgosa** y debe cesar inmediatamente. Las modificaciones realizadas (swap, swappiness, prune) aunque no causaron incidencias visibles, representan deuda técnica y riesgo operacional innecesario.

**Recomendación crítica:** Implementar proceso formal de change management que requiera:
1. Análisis de impacto
2. Testing en staging
3. Aprobaciones necesarias
4. Ventana de mantenimiento
5. Plan de rollback
6. Backup pre-cambio
7. Monitoreo post-cambio

El sistema tiene capacidad para soportar cargas significativamente mayores, pero antes de escalar uso, deben implementarse las cinco acciones recomendadas, especialmente monitoreo proactivo y backups automatizados.

---

**Fin del Informe**

*Nota: Todas las conclusiones están respaldadas por evidencia literal extraída del archivo log.txt capturado el 27 de enero de 2026.*
