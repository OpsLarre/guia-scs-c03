# Dominio 1 · Detection (P1 – P20)

> Escenarios originales escritos para practicar conceptos. No son preguntas del examen real.
> Método: **escenario → necesidad → elementos → restricciones → opciones de la A a la última**. Recién después abre la respuesta.

---

### P1 · El dominio de prueba que GuardDuty nunca vio

**Escenario.** Una cadena de farmacias tiene GuardDuty activo en todas sus cuentas, con una cuenta de seguridad como admin delegado. Para validar las alertas, el equipo lanza una EC2 en una VPC de laboratorio y consulta varias veces uno de los dominios de prueba que documenta GuardDuty. Pasan dos días y no aparece ningún hallazgo de DNS. Esa VPC tiene un *DHCP options set* que apunta a los servidores DNS corporativos, a los que llega por VPN.

**Pregunta.** ¿Cuál es la causa más probable?

- A. GuardDuty solo analiza DNS si se activa Runtime Monitoring en la instancia.
- B. Hay que activar Route 53 Resolver query logging para que GuardDuty reciba las consultas.
- C. Las consultas no pasan por el Route 53 Resolver de la VPC, así que GuardDuty no las ve.
- D. Los hallazgos de DNS tardan hasta 72 horas en publicarse en el admin delegado.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A** ❌ Runtime Monitoring agrega visibilidad del sistema operativo, pero el análisis de DNS es una fuente base de GuardDuty.
- **B** ❌ GuardDuty consume los logs de DNS por su cuenta. No necesitas activar query logging.
- **C** ✅ GuardDuty solo ve las consultas que resuelve el **Route 53 Resolver** (AmazonProvidedDNS). Con DNS propio vía DHCP options, esas consultas nunca llegan a su fuente de datos.
- **D** ❌ No existe esa demora. El problema es la fuente de datos, no el tiempo.

**Lección.** ¿DNS propio? GuardDuty queda ciego para DNS.
</details>

### P2 · Que alguien se entere cuando empiece un DDoS

**Escenario.** Un medio digital protege su distribución de CloudFront y su zona de Route 53 con Shield Advanced. También usa GuardDuty, Inspector y Firewall Manager. El equipo de guardia quiere recibir una notificación cuando se detecte un DDoS contra esos recursos.

**Pregunta.** ¿Qué solución cumple el requisito?

- A. Alarma de CloudWatch sobre la métrica `DDoSDetected` de Shield Advanced, con aviso por SNS.
- B. Regla de EventBridge sobre los hallazgos `Backdoor:EC2/DenialOfService` de GuardDuty.
- C. Notificaciones de cumplimiento de Firewall Manager.
- D. Hallazgos de alcanzabilidad de red de Inspector.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ Shield Advanced publica métricas en CloudWatch, como `DDoSDetected`, para cada recurso protegido. Una alarma sobre esa métrica más SNS es el patrón nativo.
- **B** ❌ Ese hallazgo indica que **tu** instancia participa en un DoS hacia afuera, no que te atacan.
- **C** ❌ Firewall Manager avisa cuando un recurso no cumple una política, no cuando hay un ataque.
- **D** ❌ Inspector evalúa exposición y vulnerabilidades, no ataques en curso.

**Lección.** Detectar DDoS = métricas de **Shield Advanced**.
</details>

### P3 · Solo me importa cómo quedó al final del día

**Escenario.** Durante los despliegues, un pipeline modifica decenas de veces al día los security groups de un entorno de pruebas. El área de cumplimiento solo necesita conocer el **estado resultante** de cada recurso una vez al día y evaluarlo contra sus reglas, pagando lo menos posible por el registro.

**Pregunta.** ¿Qué solución cumple con el MENOR esfuerzo operativo?

- A. Consultar en CloudTrail Lake el último evento `AuthorizeSecurityGroupIngress` de cada grupo.
- B. AWS Config con frecuencia de registro **diaria** para ese tipo de recurso, más Config rules.
- C. Un metric filter en CloudWatch Logs que guarde el último cambio de cada grupo.
- D. AWS Cloud Map con un informe diario de configuración.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

- **A** ❌ CloudTrail guarda **eventos**: tendrías que reconstruir el estado a partir de muchos cambios.
- **B** ✅ Config registra el **estado** del recurso. Con registro periódico (diario) guarda solo la configuración más reciente si hubo cambios, lo que abarata el registro, y las Config rules evalúan ese estado.
- **C** ❌ Un metric filter cuenta coincidencias. No guarda configuraciones.
- **D** ❌ Cloud Map es descubrimiento de servicios. Es un distractor.

**Lección.** Estado y cumplimiento = **Config**. Eventos = CloudTrail.
</details>

### P4 · El trail que nació en una sola región

**Escenario.** Hace años, una startup de videojuegos creó su trail con `aws cloudtrail create-trail` en us-east-1. Ahora también opera en sa-east-1, y en el bucket no aparece ningún evento de esa región.

**Pregunta.** ¿Qué hacer con el MENOR esfuerzo y sin duplicar costos?

- A. Crear un segundo trail en sa-east-1 que entregue al mismo bucket.
- B. Crear un event data store de CloudTrail Lake solo para sa-east-1.
- C. Activar la replicación del bucket hacia sa-east-1.
- D. Ejecutar `update-trail --is-multi-region-trail` sobre el trail existente.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

- **A** ❌ Funciona, pero son dos trails que mantener, y cada región nueva exigiría otro.
- **B** ❌ Agrega otro producto y otro costo para algo que se resuelve con un cambio.
- **C** ❌ Replicar el bucket no captura las llamadas a la API de otra región.
- **D** ✅ Los trails creados por CLI o API son de una sola región por defecto. Un solo cambio los vuelve multirregión, con el mismo bucket y sin duplicados.

**Lección.** Corrige **el mismo** trail; no crees otro.
</details>

### P5 · Cobertura para las cuentas que aún no existen

**Escenario.** Un holding con 40 cuentas en AWS Organizations compra empresas con frecuencia, y sus cuentas se suman a la organización. Auditoría exige que **toda** cuenta, actual o futura, entregue CloudTrail al bucket de la cuenta de logs.

**Pregunta.** ¿Qué debe hacer el equipo de seguridad?

- A. Una regla de Config `cloudtrail-enabled` en cada cuenta.
- B. Una SCP que niegue `cloudtrail:StopLogging` y `cloudtrail:DeleteTrail`.
- C. Un organization trail creado desde la management account o el admin delegado de CloudTrail.
- D. Una Lambda en cada cuenta que cree un trail si no encuentra ninguno.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A** ❌ Detecta el problema, pero no crea el trail.
- **B** ❌ Protege los trails que ya existen. No crea ninguno donde falta.
- **C** ✅ Un **organization trail** se aplica a todas las cuentas miembro, también a las que se unan después, y los miembros no pueden modificarlo.
- **D** ❌ Código y mantenimiento por cuenta, y llega tarde.

**Lección.** "Todas las cuentas, incluidas las futuras" = **organization trail**.
</details>

### P6 · Si alguien apaga CloudTrail, que vuelva solo

**Escenario.** Un banco detectó que un administrador detuvo el logging de un trail en una región "para probar algo". Quieren que, si vuelve a ocurrir en cualquier región, el logging se reactive automáticamente y sin código propio.

**Pregunta.** ¿Cuál es la solución MÁS eficiente?

- A. Regla administrada de Config que verifique CloudTrail, con remediación automática mediante un runbook de SSM Automation que lo reactive.
- B. Regla de EventBridge sobre el evento `StartLogging` que invoque una Lambda que llame a `StartLogging`.
- C. Alarma de CloudWatch con "origen de eventos" `cloudtrail.amazonaws.com` y nombre de evento `StopLogging`.
- D. Revisar a diario el chequeo de logging de Trusted Advisor.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ Detección más remediación nativa con un runbook administrado, sin escribir código.
- **B** ❌ Escucha el evento equivocado: el que importa es `StopLogging`. Además, implica código propio.
- **C** ❌ Una alarma de CloudWatch no se configura con origen y nombre de evento; eso es EventBridge.
- **D** ❌ Revisar no es remediar, y es manual.

**Lección.** "Que se corrija solo, sin código" = **Config + remediación con SSM**.
</details>

### P7 · Quién descargó cada contrato

**Escenario.** El área legal guarda contratos en un bucket. Ante una disputa, necesita saber qué identidad descargó cada objeto, desde qué IP y a qué hora, en formato JSON y con pocos minutos de retraso, para enviarlo a su SIEM.

**Pregunta.** ¿Qué solución cumple?

- A. S3 server access logs.
- B. Macie con un job diario sobre el bucket.
- C. CloudTrail **data events** para S3 en ese bucket.
- D. Una regla de Config que registre el acceso a los objetos.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A** ❌ Llegan con retraso (*best effort*) y en texto plano, no en JSON estructurado.
- **B** ❌ Macie clasifica datos sensibles. No audita accesos.
- **C** ✅ Los data events registran cada `GetObject` con identidad, IP y hora, en JSON. No vienen activados: por defecto solo se registran los management events.
- **D** ❌ Config registra configuración, no lecturas.

**Lección.** Quién leyó o escribió objetos = **data events**.
</details>

### P8 · Qué IPs reciben errores 4xx en la API (elige 2)

**Escenario.** Un equipo de producto tiene una API REST en API Gateway. Quiere hacer consultas puntuales del tipo "qué IPs y qué rutas reciben más errores 4xx esta semana", sin escribir parsers y con el MENOR esfuerzo.

**Pregunta.** ¿Qué dos pasos cumplen?

- A. Activar access logging en el stage hacia CloudWatch Logs.
- B. Crear un trail de CloudTrail filtrado por `sourceIPAddress`.
- C. Activar las métricas detalladas de CloudWatch en el stage.
- D. Consultar los logs con CloudWatch Logs Insights.
- E. Activar X-Ray y buscar las IPs en el mapa de servicios.

<details><summary>Ver respuesta</summary>

**Respuesta: A y D**

- **A** ✅ El access log registra cada solicitud (IP, ruta, estado, latencia) con el formato que definas.
- **B** ❌ CloudTrail registra la gestión de la API (plano de control), no las llamadas de los clientes.
- **C** ❌ Las métricas son agregadas: no dan el detalle por IP.
- **D** ✅ Logs Insights descubre los campos y permite consultas sin parsear.
- **E** ❌ X-Ray sirve para trazas y latencias, no para consultas ad hoc de acceso.

**Lección.** API Gateway: access logs + **Logs Insights**.
</details>

### P9 · Un dashboard de bots en el checkout

**Escenario.** Un retail recibe intentos de bots contra el checkout, que está detrás de un ALB. El equipo de inteligencia de amenazas tiene una lista de IPs sospechosas y quiere un dashboard que cruce esa lista con los access logs del ALB.

**Pregunta.** ¿Qué solución cumple?

- A. Enviar los access logs del ALB directamente a CloudWatch Logs y usar Logs Insights.
- B. Enviar los access logs del ALB a S3, consultarlos con Athena y visualizarlos con QuickSight.
- C. Enviar los access logs del ALB directamente a OpenSearch Service.
- D. Enviar los access logs del ALB a Kinesis Data Streams y de ahí a Redshift.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

- **A, C, D** ❌ El ALB entrega sus access logs **solo a S3**. Ninguno de esos destinos es directo.
- **B** ✅ Destino nativo, SQL para cruzar con la lista de IPs y visualización encima.

**Lección.** Logs de ALB/NLB → **S3** (y Athena encima).
</details>

### P10 · Analizar ataques de capa 7 sin gastar de más

**Escenario.** Una aseguradora tiene AWS WAF en su API pública y quiere investigar patrones de ataque de capa 7 sobre meses de logs, con consultas SQL rápidas y baratas.

**Pregunta.** ¿Qué solución cumple?

- A. Enviar los logs de WAF a S3 y consultarlos con Athena usando *partition projection*.
- B. Consultar los logs de WAF en el historial de eventos de CloudTrail.
- C. Crear alarmas de CloudWatch sobre las métricas de WAF, sin consultas.
- D. Enviar los logs de WAF a CloudTrail Lake y consultarlos con SQL.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ S3 es un destino nativo de los logs de WAF, y *partition projection* hace que Athena lea solo las particiones necesarias: más rápido y más barato.
- **B, D** ❌ WAF no registra tráfico en CloudTrail. CloudTrail solo vería las llamadas a la API de WAF (por ejemplo, cambiar un web ACL).
- **C** ❌ Las métricas no permiten analizar patrones en detalle.

**Lección.** Logs de WAF → CloudWatch Logs, S3 o Firehose. **Nunca CloudTrail.**
</details>

### P11 · Anomalías en los logs de EKS

**Escenario.** Una plataforma de pagos en EKS quiere detectar automáticamente comportamientos anómalos en sus logs de aplicación (por ejemplo, un pico raro de errores de autenticación), casi en tiempo real, y avisar al equipo de seguridad.

**Pregunta.** ¿Qué solución cumple?

- A. Exportar los logs a S3 cada hora y revisarlos con Athena.
- B. Activar Container Insights y una alarma de CPU alta.
- C. Usar Amazon Detective sobre los logs de la aplicación.
- D. Enviar los logs a CloudWatch Logs, crear un metric filter y una alarma con umbral de **anomaly detection** que avise por SNS.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

- **A** ❌ No es casi en tiempo real ni detecta anomalías por sí solo.
- **B** ❌ La CPU no refleja errores de autenticación.
- **C** ❌ Detective investiga hallazgos de seguridad, no logs de aplicación.
- **D** ✅ El metric filter convierte el patrón en métrica, y la alarma con anomaly detection aprende la banda normal y avisa cuando se sale.

**Lección.** Anomalías en logs = metric filter + alarma con **anomaly detection**.
</details>

### P12 · Un data lake de seguridad para toda la organización

**Escenario.** Una organización con 60 cuentas quiere centralizar CloudTrail, VPC Flow Logs y Route 53 Resolver query logs de todas las cuentas en un formato estándar, poder consultarlos con SQL tras un incidente y dar acceso a su SIEM de terceros, con el menor trabajo de integración.

**Pregunta.** ¿Qué solución cumple?

- A. Enviar todo a CloudWatch Logs y "consultarlo" con subscription filters.
- B. Amazon Security Lake con un admin delegado, consultas con Athena y un suscriptor para el SIEM.
- C. Enviar todo a DynamoDB y consultar por clave primaria.
- D. Enviar todo a CloudWatch Logs y "consultarlo" con metric filters.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

- **A, D** ❌ Los subscription y metric filters reenvían o cuentan eventos. No son herramientas de consulta.
- **B** ✅ Security Lake recoge esas fuentes de forma nativa en toda la organización, las normaliza en **OCSF**, las guarda en S3 (consultables con Athena) y admite suscriptores de terceros.
- **C** ❌ Ninguna de esas fuentes entrega a DynamoDB, y consultar por clave no sirve para forense.

**Lección.** "Formato estándar / OCSF / data lake de seguridad" = **Security Lake**.
</details>

### P13 · Logs que desaparecen con el scale-in

**Escenario.** Una app de reservas corre en un Auto Scaling group y escribe sus logs en el disco local. Después de cada scale-in faltan horas de logs. Deben conservarse al menos un año.

**Pregunta.** ¿Qué recomendar?

- A. Un lifecycle hook que espere una hora antes de terminar la instancia.
- B. Montar EFS y copiar los logs con un cron nocturno.
- C. Instalar el agente de CloudWatch en la AMI y enviar los logs a CloudWatch Logs con retención de un año.
- D. Tomar un snapshot del volumen de cada instancia antes de terminarla.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A** ❌ Solo retrasa el problema y no centraliza nada.
- **B** ❌ Todo lo escrito entre una copia y otra se pierde.
- **C** ✅ Los logs salen casi en tiempo real hacia un almacenamiento durable, con la retención que configures.
- **D** ❌ Costoso, frágil y difícil de consultar.

**Lección.** Instancias efímeras = **agente de CloudWatch**.
</details>

### P14 · Avisar antes de perder una clave KMS

**Escenario.** Un administrador programó por error la eliminación de una clave KMS que cifra backups. Por suerte, alguien lo vio a tiempo. Seguridad quiere que, de ahora en adelante, se avise al equipo en cuanto alguien intente deshabilitar o eliminar una clave.

**Pregunta.** ¿Qué solución cumple?

- A. Regla de EventBridge sobre `DeleteAlias` que avise por SNS.
- B. Regla de EventBridge sobre `DisableKey` y `ScheduleKeyDeletion` que avise por SNS.
- C. Una "política de SNS" que detecte llamadas a `ScheduleKeyDeletion`.
- D. Definir una fecha de eliminación al crear cada clave.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

- **A** ❌ Borrar un alias no elimina la clave.
- **B** ✅ La eliminación tiene una espera obligatoria de 7 a 30 días después de `ScheduleKeyDeletion`: hay tiempo para avisar y cancelar.
- **C** ❌ SNS entrega mensajes; no detecta llamadas a la API.
- **D** ❌ No existe esa opción al crear una clave.

**Lección.** KMS no borra al instante: **EventBridge** sobre `ScheduleKeyDeletion` te da margen.
</details>

### P15 · Encontrar datos personales y avisar a un tópico existente

**Escenario.** Una universidad sospecha que en un bucket compartido hay archivos con números de documento de identidad. Quiere detectarlos y enviar los resultados a un tópico SNS que ya usa su mesa de ayuda, con el MENOR esfuerzo de implementación.

**Pregunta.** ¿Qué solución cumple?

- A. Macie con managed data identifiers y una regla de EventBridge hacia el tópico SNS.
- B. Una Lambda propia que busque patrones con expresiones regulares.
- C. AWS Config con una regla que inspeccione el contenido de los objetos.
- D. GuardDuty S3 Protection con aviso a SNS.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ Macie clasifica datos sensibles y publica sus hallazgos en EventBridge, que los envía a SNS.
- **B** ❌ Código propio = más esfuerzo.
- **C** ❌ Config no lee el contenido de los objetos.
- **D** ❌ GuardDuty detecta amenazas, no datos sensibles.

**Lección.** Datos sensibles en S3 = **Macie** (+ EventBridge para avisar).
</details>

### P16 · Miles de buckets: priorizar antes de escanear

**Escenario.** Una empresa de logística tiene unos 3.000 buckets con miles de millones de objetos. Quiere saber cuáles tienen datos sensibles y luego analizar esos a fondo, con el MENOR esfuerzo administrativo y sin pagar un escaneo completo de todo.

**Pregunta.** ¿Qué solución cumple?

- A. Un job de Macie que escanee completos todos los buckets cada semana.
- B. Una Lambda en cada evento `PutObject` que lance un job de Macie por objeto.
- C. Replicar todos los buckets a otra cuenta y escanear allí las copias.
- D. Macie **automated sensitive data discovery** y, después, jobs dirigidos a los buckets marcados.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

- **A** ❌ Caro e innecesario.
- **B** ❌ Código propio, y no cubre los objetos que ya existen.
- **C** ❌ Duplica costos y amplía la exposición de los datos.
- **D** ✅ El descubrimiento automático muestrea de forma continua para priorizar, y los jobs dirigidos analizan a fondo solo lo necesario.

**Lección.** Muchos buckets = **automated discovery** primero, jobs después.
</details>

### P17 · Un inventario de datos sensibles en un solo lugar

**Escenario.** Una aseguradora tiene una cuenta por entorno y una cuenta de seguridad dentro de AWS Organizations. Quiere ver en un solo panel qué buckets de todas las cuentas tienen datos sensibles.

**Pregunta.** ¿Qué solución cumple?

- A. Inspector en cada cuenta, con resultados en Trusted Advisor.
- B. Cuenta de seguridad como admin delegado de Inspector, buscando datos sensibles.
- C. Macie en cada cuenta, con resultados en Trusted Advisor.
- D. Cuenta de seguridad como admin delegado de Macie y de Security Hub, con los hallazgos de Macie publicados en Security Hub.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

- **A, B** ❌ Inspector busca vulnerabilidades, no datos sensibles.
- **C** ❌ Trusted Advisor no centraliza hallazgos de Macie.
- **D** ✅ Macie gestionado de forma central por el admin delegado, con los hallazgos visibles en Security Hub junto con los demás.

**Lección.** Centralizar = **admin delegado** + Security Hub.
</details>

### P18 · Investigar un rol con comportamiento extraño

**Escenario.** Tras varios hallazgos de GuardDuty sobre un rol de despliegue, el analista quiere ver qué IPs usó ese rol, qué APIs llamó y cómo cambió su comportamiento respecto de su línea base, sin construir consultas desde cero.

**Pregunta.** ¿Qué servicio usar?

- A. AWS Audit Manager con una evaluación del rol.
- B. Amazon Inspector con un escaneo del rol.
- C. IAM Access Analyzer con un análisis de acceso no usado.
- D. Amazon Detective.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

- **A** ❌ Audit Manager reúne evidencia de cumplimiento.
- **B** ❌ Inspector escanea cómputo (EC2, ECR, Lambda), no roles.
- **C** ❌ Muestra permisos que no se usan, no investiga un incidente.
- **D** ✅ Detective construye grafos de comportamiento por entidad (rol, usuario, IP) a partir de CloudTrail, VPC Flow Logs y GuardDuty.

**Lección.** Investigar y causa raíz = **Detective**.
</details>

### P19 · ¿De verdad está minando?

**Escenario.** GuardDuty reporta un hallazgo de minería de criptomonedas en una EC2 de un equipo de análisis de datos, que a veces corre procesos intensivos legítimos. Antes de aislarla, hay que **validar** el hallazgo y estimar su alcance.

**Pregunta.** ¿Qué evidencia es la MÁS útil?

- A. El uso de CPU en CloudWatch y la táctica MITRE ATT&CK del hallazgo.
- B. Cuántos hallazgos tiene la instancia y su fecha de lanzamiento.
- C. El proceso asociado al hallazgo (Runtime Monitoring), las consultas DNS a dominios de pools de minería y las conexiones salientes en VPC Flow Logs.
- D. El historial de Session Manager y la severidad del hallazgo.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A** ❌ La CPU alta también la generan los procesos legítimos de ese equipo, y la táctica MITRE describe, no valida.
- **B** ❌ Contar hallazgos no confirma nada.
- **C** ✅ Es evidencia directa: qué proceso corre, a qué dominios resuelve y hacia dónde se conecta.
- **D** ❌ Ayuda poco a confirmar la minería.

**Lección.** Validar un hallazgo = buscar **evidencia directa** de la actividad.
</details>

### P20 · Ninguna base de datos pública (elige 3)

**Escenario.** Una fintech prohíbe que cualquier instancia de RDS sea accesible públicamente. Quiere detectar el incumplimiento y avisar al equipo casi en tiempo real, usando servicios administrados.

**Pregunta.** ¿Qué tres pasos cumplen?

- A. Regla administrada de Config `rds-instance-public-access-check`.
- B. Event notifications de RDS hacia una cola SQS.
- C. Regla de EventBridge que reaccione al cambio de cumplimiento de esa regla de Config.
- D. Una Lambda que "notifique a Config" cada vez que cambie una instancia.
- E. Un tópico SNS como destino de la regla de EventBridge.
- F. Una alarma de CloudWatch sobre la métrica de conexiones de RDS.

<details><summary>Ver respuesta</summary>

**Respuesta: A, C y E**

- **A** ✅ Detecta las instancias públicas.
- **B** ❌ Las event notifications de RDS no evalúan cumplimiento, y SQS no avisa a personas.
- **C** ✅ Config publica en EventBridge cada cambio de estado de cumplimiento.
- **D** ❌ Integración inventada y código innecesario.
- **E** ✅ Entrega el aviso.
- **F** ❌ Las conexiones no dicen si la instancia es pública.

**Lección.** Patrón clásico: **Config rule → EventBridge → SNS**.
</details>

---

[⬅️ Índice de preguntas](README.md) · [Siguiente dominio ➡️](02-incident-response.md)
