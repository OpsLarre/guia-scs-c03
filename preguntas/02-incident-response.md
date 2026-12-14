# Dominio 2 · Incident Response (P21 – P34)

> Escenarios originales escritos para practicar conceptos. No son preguntas del examen real.
> 🔥 = caso difícil: la respuesta incluye el análisis completo con el método de 6 pasos.

---

### P21 · 🔥 Descargas masivas con credenciales robadas

**Escenario.** Una red de clínicas guarda historias médicas en S3, varios cientos de TB. GuardDuty lanza `Exfiltration:S3/AnomalousBehavior`: alguien usa credenciales **temporales** del rol de una EC2 (con `s3:GetObject` sobre el bucket) y ya está descargando. El parche de la aplicación vulnerable tardará unas 4 horas, y las demás aplicaciones de la clínica leen el mismo bucket.

**Pregunta.** ¿Qué acción detiene al atacante de inmediato con el menor impacto en el negocio?

- A. Mover la EC2 a un security group sin reglas.
- B. Revocar las sesiones activas del rol del instance profile.
- C. Agregar una bucket policy que niegue `s3:GetObject` a todos durante 4 horas.
- D. Activar Object Lock en los objetos que Macie marque como sensibles.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

**Necesidad.** Cortar **ya** el uso de unas credenciales que salieron de la instancia.

**Restricciones.** Inmediato, dirigido al vector real (las credenciales) y sin frenar a las aplicaciones legítimas.

- **A** ❌ Es buena práctica forense, pero el atacante ya sacó las credenciales y las usa desde su máquina. Además, un SG no corta conexiones ya rastreadas.
- **B** ✅ *Revoke active sessions* agrega la política `AWSRevokeOlderSessions`: un Deny de todo si `aws:TokenIssueTime` es anterior a ese momento. Las credenciales robadas dejan de funcionar al instante, **estén donde estén**. La instancia legítima obtiene credenciales nuevas sola.
- **C** ❌ Detiene al atacante, pero también a todas las aplicaciones de la clínica durante 4 horas. Si existe una acción dirigida al vector exacto, esa es la esperada.
- **D** ❌ Object Lock impide borrar o sobrescribir, **no leer**.

**Argumentos que no se sostienen**
- *"El atacante tiene las credenciales en caché"*: la revocación **deniega** las peticiones firmadas con ese token; la caché no importa.
- *"Volverá a asumir el rol"*: no puede hacer `AssumeRole` sobre un rol de instancia. Sí podría robar credenciales nuevas desde la instancia, y por eso el siguiente paso es aislarla.

**Lección.** Orden: **revocar → aislar → preservar evidencia → investigar → corregir (IMDSv2)**.
</details>

### P22 · Las credenciales de la instancia se usan desde otro país

**Escenario.** GuardDuty reporta `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS` para la EC2 que sirve el portal de clientes de una agencia de viajes.

**Pregunta.** ¿Cuál es el primer paso para negar el acceso a quien las usa?

- A. Instalar el agente de Inspector y buscar CVE en la instancia.
- B. Eliminar las reglas del SG que permiten tráfico desde 0.0.0.0/0.
- C. Revocar en IAM las sesiones activas del rol asociado al instance profile.
- D. Generar un inventario de software con Systems Manager.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A, D** ❌ Sirven para investigar después, no para contener.
- **B** ❌ No afecta a credenciales que ya están fuera de AWS.
- **C** ✅ Invalida las credenciales robadas sin importar desde dónde se usen.

**Lección.** Credenciales de instancia filtradas → primero **revocar sesiones**.
</details>

### P23 · 🔥 Claves de acceso subidas a un repositorio público (elige 2)

**Escenario.** Un practicante subió a un repositorio público un script con la access key y la secret key de un usuario IAM que tiene acceso a datos internos. Seguridad necesita (1) saber si alguien llegó a usar esas claves y (2) impedir que se usen.

**Pregunta.** ¿Qué dos acciones cumplen?

- A. Crear una access key nueva para el usuario.
- B. Desactivar la access key expuesta.
- C. Usar IAM Access Analyzer para saber quién usó la clave.
- D. Generar el credential report de IAM y revisar el último uso de la clave.
- E. Crear una regla de GuardDuty que bloquee esa clave.

<details><summary>Ver respuesta</summary>

**Respuesta: B y D**

**Necesidad.** Una acción que **detecte** y otra que **contenga**.

- **A** ❌ Un usuario puede tener **dos** keys activas: la filtrada sigue funcionando.
- **B** ✅ Toda llamada firmada con ella se rechaza al instante. Desactivarla (en lugar de borrarla) la conserva para la investigación.
- **C** ❌ Access Analyzer detecta accesos externos, accesos no usados y valida políticas. No reconstruye quién usó una clave (eso es CloudTrail).
- **D** ✅ El credential report incluye `access_key_1_last_used_date`, `_region` y `_service`, que miden el uso de la **API** (el login es otra columna, `password_last_used`). Solo guarda el último uso, pero basta para saber si hubo uso después de la publicación.
- **E** ❌ GuardDuty detecta; **no bloquea**.

**Objeción frecuente.** *"El credential report solo dice el último login."* No: tiene columnas separadas para la contraseña y para cada access key.

**Lección.** Contener = **desactivar**. Detectar = credential report (rápido) y CloudTrail (detalle).
</details>

### P24 · Una cuenta de Identity Center comprometida

**Escenario.** Una empresa usa IAM Identity Center para todas sus cuentas, tiene un organization trail hacia S3 y un **event data store** de CloudTrail Lake a nivel de organización. Su plan de respuesta pide bloquear de inmediato a un usuario comprometido en todas las cuentas y reunir todo lo que hizo en los últimos 7 días.

**Pregunta.** ¿Qué solución cumple?

- A. Deshabilitar al usuario en Identity Center y consultar con SQL el event data store de CloudTrail Lake.
- B. Eliminar al usuario IAM con su nombre en la management account y consultar el bucket con Athena.
- C. Quitarle sus permission sets y buscar su actividad en Security Hub.
- D. Rotar las claves KMS de la organización y consultar el bucket con Logs Insights.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ El usuario vive en Identity Center, así que se bloquea ahí, y CloudTrail Lake permite consultar con SQL la actividad de toda la organización sin montar nada.
- **B** ❌ Ese usuario no es un usuario IAM de la management account. Athena sirve, pero exige crear tablas.
- **C** ❌ Security Hub no consulta la actividad de CloudTrail.
- **D** ❌ No tiene relación, y Logs Insights no consulta S3.

**Matiz.** Deshabilitar al usuario impide nuevos inicios de sesión. Las sesiones ya emitidas en las cuentas duran hasta que expiran, así que en un incidente real también se revocan las sesiones de los roles que creó Identity Center.

**Lección.** Usuario de Identity Center → se bloquea en **Identity Center**.
</details>

### P25 · Volver al minuto previo al ataque

**Escenario.** Un ransomware empezó a cifrar registros de una base Aurora MySQL hace 3 días, a las 22:40. El clúster tiene backups automáticos con 10 días de retención y un snapshot manual de hace una semana.

**Pregunta.** ¿Cómo recuperar la última versión buena con la menor pérdida de datos?

- A. Restaurar el snapshot manual de hace una semana.
- B. Hacer un point-in-time restore a hace 10 días.
- C. Hacer un point-in-time restore a hace 3 días, a las 22:39.
- D. Restaurar el snapshot automático más cercano a esa hora.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A, D** ❌ Un snapshot implica perder todo lo posterior a él.
- **B** ❌ Pierde días de datos válidos.
- **C** ✅ Con backups automáticos, el point-in-time restore permite elegir el instante exacto, dentro del período de retención.

**Lección.** Volver a "justo antes" = **point-in-time restore**.
</details>

### P26 · 🔥 La sesión SSH que sobrevive al aislamiento

**Escenario.** En un simulacro, un ingeniero abre una sesión SSH a una EC2 (simulando al atacante). Luego borra todas las reglas del SG de esa instancia y deja solo SSH desde la IP del equipo forense. La sesión SSH sigue viva, aunque un ping nuevo ya no responde. Cada instancia tiene **su propio SG**, y en la subred hay muchas otras instancias.

**Pregunta.** ¿Cómo cortar también la conexión ya abierta sin afectar a otras instancias ni al equipo forense?

- A. Quitar la regla del puerto 22 y dar acceso forense por Session Manager.
- B. Una NACL en la subred que niegue todo el tráfico de entrada y de salida.
- C. Un documento de SSM que active un firewall de host dentro de la instancia.
- D. Agregar al SG de la instancia reglas que permitan todo el tráfico de entrada y de salida con 0.0.0.0/0 y borrarlas de inmediato.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

**Elementos.** SG dedicado por instancia, subred compartida, acceso forense obligatorio y **connection tracking** (los SG son stateful, y una conexión rastreada sobrevive al borrar la regla que la permitió).

- **A** ❌ Es buena idea para el forense, pero no corta la sesión SSH ya rastreada.
- **B** ❌ Una NACL sí corta conexiones existentes (es stateless), pero afecta a **toda** la subred y también bloquea al forense.
- **C** ❌ El control queda dentro de una instancia comprometida, donde el atacante podría quitarlo.
- **D** ✅ Si todo está permitido en ambas direcciones desde y hacia 0.0.0.0/0, AWS **deja de rastrear** esos flujos. Un flujo no rastreado se corta en cuanto se elimina la regla. Solo se toca el SG de esa instancia. *Matiz:* funciona con conexiones activas; con conexiones inactivas puede no ser inmediato.

**Lección.** Rastreada = sobrevive. No rastreada = muere al quitar la regla.
</details>

### P27 · Aislar sola cualquier instancia que mine

**Escenario.** Una empresa tiene un SG `cuarentena` sin reglas de salida y una Lambda que mueve una instancia a ese SG. GuardDuty y Config están activos en todas las regiones.

**Pregunta.** ¿Cómo hacer que la Lambda se ejecute ante los hallazgos de minería de GuardDuty?

- A. Una regla de EventBridge con un patrón para los hallazgos `CryptoCurrency:EC2/*` de GuardDuty y la Lambda como destino.
- B. Configurar en GuardDuty la Lambda como destino de sus hallazgos.
- C. Una regla de Config que detecte el "cambio" `CryptoCurrency:EC2/*`.
- D. Una regla de EventBridge que escuche a Config cuando detecte minería.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ GuardDuty publica sus hallazgos en EventBridge, y EventBridge invoca la Lambda.
- **B** ❌ GuardDuty no invoca Lambdas directamente.
- **C, D** ❌ Config evalúa configuraciones; no detecta amenazas.

**Lección.** **GuardDuty → EventBridge → Lambda/SSM**.
</details>

### P28 · 🔥 Ordering: un botón para aislar desde Security Hub

**Escenario.** Ya existe una Lambda que aísla una EC2. Los analistas quieren dispararla desde la consola de Security Hub (la funcionalidad de *custom actions* está en Security Hub CSPM) sobre hallazgos de EC2.

**Pregunta.** Elige y ordena **3** pasos:

- Crear un *filter set* y aplicarlo a la regla de EventBridge.
- Crear una custom action en Security Hub.
- Crear una regla de EventBridge cuyo patrón incluya el ARN de la custom action y que invoque la Lambda.
- Seleccionar los hallazgos de EC2 y elegir la custom action.

<details><summary>Ver respuesta</summary>

**Respuesta:** 1) Crear la custom action → 2) Crear la regla de EventBridge → 3) Seleccionar los hallazgos y ejecutar la action.

- **Filter set** ❌ Solo filtra la vista de la consola. No se aplica a EventBridge.
- La regla necesita el **ARN** que se genera al crear la custom action, y no puedes usar la action antes de que exista la regla que la conecta.

**Lección.** **Crear → conectar → usar.**
</details>

### P29 · 🔥 La clave del atacante que no termina de morir

**Escenario.** Tras contener un ataque en varias regiones, queda una clave KMS creada por el atacante, con key policy `kms:*`. Ayer se programó su eliminación con 7 días de espera, pero hoy aparece en estado `PendingReplicaDeletion` y el atacante sigue cifrando con su ID. El ID empieza con `mrk-`.

**Pregunta.** ¿Qué hacer para eliminarla lo antes posible?

- A. Iniciar sesión como root y repetir la eliminación.
- B. Darse `kms:*` y repetir la eliminación.
- C. Deshabilitar la clave y programar la eliminación con 30 días.
- D. Ubicar las regiones donde existen réplicas de esa clave y programar su eliminación con 7 días.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

**Elementos.** `mrk-` = clave **multirregión**. El ataque abarcó varias regiones. La key policy ya permite todo.

- **A, B** ❌ No es un problema de permisos.
- **C** ❌ 30 días es el máximo, y deshabilitar la primaria **no** deshabilita sus réplicas.
- **D** ✅ La primaria queda en `PendingReplicaDeletion` hasta que se eliminen sus réplicas, que siguen activas y usables. `describe-key` muestra `MultiRegionConfiguration` con las regiones de las réplicas.

**Lección.** Lee el ID: **`mrk-`** cambia la respuesta.
</details>

### P30 · 🔥 Permisos distintos para incidentes simultáneos

**Escenario.** El equipo de respuesta usa un rol entre cuentas mediante STS. Una misma persona puede atender a la vez un incidente de S3 y otro de EC2, y la política exige que cada sesión tenga solo los permisos de su incidente.

**Pregunta.** ¿Qué solución cumple?

- A. Un rol sin permisos y una session policy con los permisos de cada incidente.
- B. Un rol con todos los permisos de respuesta y un permissions boundary que se ajusta según el incidente.
- C. Un rol con todos los permisos de respuesta y una **session policy** distinta en cada `AssumeRole`.
- D. Una Lambda por incidente que crea un rol temporal con su propio boundary.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

**Restricciones.** El mecanismo debe ser **por sesión**, no por rol.

- **A** ❌ Las session policies **no conceden**: la intersección con "nada" da nada.
- **B** ❌ El boundary es **fijo** para el rol: cambiarlo afecta a todas las sesiones a la vez.
- **C** ✅ El permiso efectivo es la **intersección** entre la política del rol y la session policy. Cada sesión lleva la suya, así que conviven sesiones con permisos distintos.
- **D** ❌ Complejo, crea roles al vuelo y no aporta nada.

**Lección.** Session policy = **por sesión**. Boundary = **por entidad**. Ninguno concede.
</details>

### P31 · 🔥 La instancia forense que arranca y se apaga

**Escenario.** EC2 Image Builder genera una AMI forense cuyos snapshots están cifrados con una clave KMS administrada por el cliente. Un analista entra con un **rol federado** de la misma cuenta, lanza la AMI y la instancia pasa a `terminated` segundos después, con `Client.InternalError`.

**Pregunta.** ¿Qué permite que la instancia arranque?

- A. Permitir `ec2:StartInstances` al rol federado.
- B. Permitir en la key policy que el rol federado use la clave (`kms:Decrypt`, `kms:CreateGrant` y relacionados).
- C. Permitir `kms:DescribeKey` al rol federado.
- D. Permitir `ec2:DescribeImages` al rol federado.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

**Por qué ocurre.** EBS crea el volumen desde el snapshot cifrado y llama a KMS **en nombre de quien lanzó la instancia**. Si ese rol no puede usar la clave, el volumen raíz no se descifra y la instancia termina. Image Builder funcionó porque usa su propio rol.

- **A** ❌ `StartInstances` es para instancias detenidas. Lanzar usa `RunInstances`, que ya funciona.
- **B** ✅ Ataca la causa.
- **C** ❌ Permite leer metadatos de la clave, no usarla.
- **D** ❌ Solo permite ver AMIs.

**Lección.** "Arranca y se termina" = **permisos KMS** del volumen.
</details>

### P32 · Recuperación ante desastres para servidores físicos

**Escenario.** Un fabricante tiene servidores físicos y virtuales en su planta. Necesita un plan de DR en AWS con RTO menor a una hora, replicación continua, costos bajos mientras no haya desastre y recuperación automatizada.

**Pregunta.** ¿Qué solución cumple?

- A. AWS Elastic Disaster Recovery con agentes de replicación en los servidores.
- B. AWS Backup "replicando" directamente los servidores físicos.
- C. Snapshots diarios exportados como AMIs a S3.
- D. Direct Connect con una Lambda que lanza instancias desde AMIs genéricas.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ Replicación continua a nivel de bloque hacia un área de staging de bajo costo, con lanzamiento automatizado en minutos.
- **B** ❌ AWS Backup no replica así servidores físicos on-prem.
- **C** ❌ No es continuo; el RPO sería de un día.
- **D** ❌ No replica datos; es una solución artesanal.

**Lección.** DR de servidores on-prem con RTO bajo = **Elastic Disaster Recovery**.
</details>

### P33 · Probar que el runbook funciona de verdad

**Escenario.** Un equipo de SRE escribió un runbook: si se cae una instancia de la capa web, una alarma de CloudWatch dispara una automatización de SSM que la reemplaza. Quieren comprobar periódicamente, en un entorno parecido a producción, que la alarma y el runbook responden, con una forma de **detener la prueba** si algo sale mal.

**Pregunta.** ¿Qué solución cumple?

- A. AWS Resilience Hub, que inyecta fallas por sí mismo durante la evaluación.
- B. Una plantilla de experimento de **AWS Fault Injection Service** que detenga instancias, con una alarma de CloudWatch como *stop condition*.
- C. Un script que termine instancias al azar en producción.
- D. VPC Reachability Analyzer contra la capa web.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

- **A** ❌ Resilience Hub evalúa la aplicación frente a objetivos de RTO y RPO y recomienda mejoras y pruebas. La inyección de fallas la ejecuta FIS.
- **B** ✅ FIS ejecuta experimentos controlados (detener instancias, generar latencia, etc.) y los detiene si se activa la alarma definida como *stop condition*.
- **C** ❌ Sin control ni condiciones de parada.
- **D** ❌ Analiza la conectividad de red. No prueba respuestas.

**Lección.** Probar el plan con fallas reales y controladas = **FIS**.
</details>

### P34 · Preservar la evidencia antes de tocar nada (elige 2)

**Escenario.** Se confirmó que una EC2 está comprometida. Legal pide conservar la evidencia de forma que no se pueda alterar, para una posible acción judicial. El equipo tiene una cuenta forense separada.

**Pregunta.** ¿Qué dos acciones son las correctas?

- A. Detener la instancia y luego capturar su memoria.
- B. Capturar la memoria con la instancia en ejecución y tomar snapshots de sus volúmenes EBS.
- C. Terminar la instancia y crear una AMI a partir de ella.
- D. Copiar la evidencia a un bucket de la cuenta forense con Object Lock en modo compliance.
- E. Guardar la evidencia en un bucket de la misma cuenta, con versionado.

<details><summary>Ver respuesta</summary>

**Respuesta: B y D**

- **A** ❌ Al detener la instancia, la memoria se pierde.
- **B** ✅ Primero lo volátil (memoria) y luego los discos (snapshots EBS).
- **C** ❌ Terminar la instancia destruye evidencia, incluida la memoria.
- **D** ✅ Una cuenta separada reduce el riesgo de que el atacante llegue a la evidencia, y Object Lock compliance impide modificarla o borrarla durante la retención.
- **E** ❌ La misma cuenta puede estar comprometida, y el versionado no impide borrar.

**Lección.** Volátil primero, y evidencia **inmutable y fuera** de la cuenta afectada.
</details>

---

[⬅️ Dominio anterior](01-detection.md) · [Índice de preguntas](README.md) · [Siguiente dominio ➡️](03-infrastructure-security.md)
