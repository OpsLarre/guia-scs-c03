# Dominio 5 · Data Protection (P74 – P89)

> Escenarios originales escritos para practicar conceptos. No son preguntas del examen real.
> 🔥 = caso difícil: la respuesta incluye el análisis completo con el método de 6 pasos.

---

### P74 · Claves en un HSM propio, con auditoría de cada uso

**Escenario.** Un procesador de pagos exige que sus claves simétricas se generen y usen dentro de un HSM de un solo inquilino bajo su control, pero quiere seguir usando la integración de KMS con S3 y EBS. Auditoría pide un registro de cada uso de las claves.

**Pregunta.** ¿Qué solución cumple?

- A. KMS con un custom key store respaldado por CloudHSM, y auditoría con Athena.
- B. KMS con un custom key store respaldado por CloudHSM, y auditoría con CloudTrail.
- C. KMS con un custom key store respaldado por CloudHSM, y auditoría con GuardDuty.
- D. Un "custom key store" de S3, y auditoría con CloudTrail.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

- **A** ❌ Athena consulta logs; no los genera.
- **B** ✅ El material vive en tu clúster de CloudHSM, usas las APIs de KMS, y CloudTrail registra cada `Encrypt`, `Decrypt` o `GenerateDataKey`.
- **C** ❌ GuardDuty detecta amenazas; no es un registro de auditoría.
- **D** ❌ S3 no crea ni guarda claves de KMS.

**Lección.** Auditar el uso de cualquier clave de KMS = **CloudTrail**.
</details>

### P75 · Material propio, APIs de KMS y alta disponibilidad

**Escenario.** Por regulación, un banco debe crear y destruir su propio material de claves en hardware dedicado, sin almacenamiento compartido, usando las APIs de KMS y con alta disponibilidad.

**Pregunta.** ¿Qué solución cumple?

- A. Un clúster de CloudHSM con **dos** HSM en AZ distintas y un custom key store en KMS.
- B. Un clúster de CloudHSM con **un** HSM y un custom key store en KMS.
- C. Claves de KMS con material importado.
- D. Un custom key store con material generado por una herramienta open source en EC2.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ HSM dedicado, APIs de KMS y alta disponibilidad. El custom key store exige al menos dos HSM activos en AZ distintas.
- **B** ❌ Sin alta disponibilidad, y no cumple el requisito del custom key store.
- **C** ❌ Una vez importado, el material vive en los HSM multiinquilino de KMS.
- **D** ❌ No existe ese tipo de key store.

**Lección.** CloudHSM con KMS = **mínimo 2 HSM** en AZ distintas.
</details>

### P76 · Otra cuenta necesita usar el CloudHSM central

**Escenario.** El equipo de criptografía tiene un clúster de CloudHSM en una cuenta central. Un equipo de otra cuenta de la organización necesita que su aplicación lo use para firmar documentos.

**Pregunta.** ¿Cómo se comparte?

- A. Un rol IAM entre cuentas con permisos sobre el clúster.
- B. Compartir con RAM el "ID del HSM".
- C. Compartir con RAM las **subredes** del clúster, permitir el tráfico en su SG y usar un usuario criptográfico (CU) del HSM.
- D. Un token de STS emitido por Identity Center para operar el HSM.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A, D** ❌ IAM no autoriza las operaciones criptográficas de CloudHSM: eso lo hacen los usuarios del propio HSM.
- **B** ❌ RAM no comparte "un HSM"; se comparten las subredes de la VPC.
- **C** ✅ El acceso es por **red** (subred compartida + SG) más un **usuario del HSM**.

**Lección.** CloudHSM = red + usuarios CU, **no IAM**.
</details>

### P77 · Snapshots cifradas para las cuentas de DR

**Escenario.** Una aerolínea copia cada noche snapshots cifradas de RDS a dos cuentas de recuperación ante desastres, que deben poder restaurarlas.

**Pregunta.** ¿Qué solución cumple?

- A. Cifrar con la clave `aws/rds` y compartirla con las cuentas de DR.
- B. Cifrar con una clave administrada por el cliente y compartirla con las cuentas de DR mediante la key policy, con permisos IAM en esas cuentas.
- C. Cifrar con `aws/rds` y "copiar" la clave a las otras cuentas con una Lambda.
- D. Exportar la clave administrada por el cliente e importarla en las cuentas de DR.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

- **A** ❌ La key policy de una clave administrada por AWS no se puede editar, así que esas snapshots no se pueden compartir.
- **B** ✅ Una clave administrada por el cliente se comparte por key policy, y cada cuenta delega el uso con IAM.
- **C, D** ❌ Las claves de KMS no se copian ni se exportan.

**Lección.** Compartir cifrado entre cuentas = **CMK** + key policy.
</details>

### P78 · Credenciales de base de datos en el repositorio

**Escenario.** Una auditoría encontró el usuario y la contraseña de una base RDS en el código de una app que corre en ECS. Deben guardarse de forma segura, rotarse automáticamente, ser accesibles solo para esa app y no aparecer en texto plano en ningún archivo, con el mínimo esfuerzo.

**Pregunta.** ¿Qué solución cumple?

- A. Parameter Store SecureString y el instance profile de los hosts de ECS.
- B. Secrets Manager y una política inline asignada directamente a la tarea.
- C. Parameter Store SecureString y el task role de la tarea.
- D. Secrets Manager con rotación administrada y el **task role** de la tarea.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

- **A** ❌ Sin rotación nativa, y el instance profile da acceso a **todas** las tareas del host.
- **B** ❌ Una política no se asigna a una tarea: va dentro de un rol.
- **C** ❌ Parameter Store no rota credenciales.
- **D** ✅ Rotación nativa para RDS y mínimo privilegio por tarea. ECS puede inyectar el secreto al iniciar la tarea.

**Lección.** Rotar credenciales de RDS = **Secrets Manager** + task role.
</details>

### P79 · Secretos en dos regiones que sobrevivan a una caída

**Escenario.** Una app corre en us-east-1 y tiene un entorno activo en us-west-2. Sus secretos deben existir en ambas regiones, cifrados con KMS, leerse con baja latencia y seguir disponibles si una región cae. No usan claves multirregión.

**Pregunta.** ¿Qué hacer después de crear los secretos en us-east-1?

- A. Que la app de us-west-2 lea los secretos desde el endpoint de us-east-1.
- B. Replicar los secretos a us-west-2 usando la clave de us-east-1.
- C. Replicar los secretos a us-west-2 cifrándolos con una clave KMS **de us-west-2**.
- D. Copiar los valores a mano a Parameter Store en us-west-2.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A** ❌ Latencia entre regiones y dependencia de us-east-1.
- **B** ❌ Las claves de KMS son regionales: sin multirregión no se usa una clave de us-east-1 en us-west-2.
- **C** ✅ Secrets Manager replica el secreto, que en cada región se cifra con una clave local.
- **D** ❌ Manual y sin sincronización ni rotación.

**Lección.** Réplicas de secretos = **clave de la región destino**.
</details>

### P80 · 🔥 Un token para una Lambda al menor costo

**Escenario.** Una API en API Gateway invoca una Lambda que necesita el token de un servicio de terceros. El token debe estar cifrado en reposo y leerse en tiempo de ejecución. No hay requisito de rotación, y la prioridad es el **costo**.

**Pregunta.** ¿Qué solución es la MÁS económica?

- A. Parameter Store **SecureString** y leerlo con el SDK.
- B. Secrets Manager y leerlo con el SDK.
- C. Un Lambda authorizer en API Gateway.
- D. Cifrarlo con KMS a mano y pasarlo como variable de entorno.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

**Restricciones.** Un solo secreto, sin rotación y con foco en costo.

- **A** ✅ Cifrado con KMS y sin costo por parámetro en el nivel estándar.
- **B** ❌ Funciona y parece lo obvio, pero cobra por secreto y por llamadas, y su ventaja (la rotación) no se pidió.
- **C** ❌ Un authorizer autoriza llamadas; no guarda tokens.
- **D** ❌ Cifrado manual, y el token queda en la configuración de la función. No es el patrón recomendado.

**Lección.** Sin rotación y con foco en costo → **Parameter Store**.
</details>

### P81 · El material importado se borró y el volumen no se adjunta

**Escenario.** Un volumen EBS cifrado con una clave KMS de material **importado** ya no se puede adjuntar, porque alguien ejecutó `DeleteImportedKeyMaterial`. El equipo guarda una copia del material original en su HSM on-prem.

**Pregunta.** ¿Cómo se recuperan los datos?

- A. Importar material nuevo en la misma clave.
- B. Reimportar **exactamente el mismo** material original en esa clave.
- C. Restaurar el volumen desde una snapshot previa.
- D. Crear una clave nueva y volver a cifrar el volumen con ella.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

- **A** ❌ Para descifrar lo que ya está cifrado, la clave necesita su material original.
- **B** ✅ Al reimportar el mismo material, la clave vuelve a descifrar la data key del volumen.
- **C** ❌ La snapshot depende de la misma clave inutilizable.
- **D** ❌ Para volver a cifrar primero hay que descifrar, y eso es justo lo que falla.

**Lección.** Material expirado o borrado → **reimportar el mismo**. Por eso guardas tu copia.
</details>

### P82 · Números de tarjeta en los logs

**Escenario.** Una pasarela de pagos descubrió que sus logs de aplicación en CloudWatch Logs contienen números de tarjeta y correos. Los desarrolladores deben seguir viendo los logs, pero enmascarados, y solo el equipo de seguridad debe poder ver el dato original.

**Pregunta.** ¿Qué solución cumple?

- A. Cifrar el log group con una clave KMS.
- B. Ejecutar Macie sobre los log groups.
- C. Una data protection policy en el log group con managed data identifiers, y `logs:Unmask` solo para el rol de seguridad.
- D. Un subscription filter con una Lambda que reescriba cada evento.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A** ❌ Cifra en reposo, pero quien puede leer el log ve el dato completo.
- **B** ❌ Macie analiza S3, no CloudWatch Logs.
- **C** ✅ CloudWatch Logs detecta y enmascara los datos al ingerirlos. Ver el original exige el permiso `logs:Unmask`.
- **D** ❌ Código propio, y el dato original sigue en el log group de origen.

**Lección.** Enmascarar PII en logs = **data protection policy** de CloudWatch Logs.
</details>

### P83 · Poder destruir el material de inmediato

**Escenario.** Un contrato exige que la empresa pueda dejar inutilizables sus datos cifrados **de inmediato**, sin esperar ningún período, y que conserve una copia del material de claves fuera de AWS. Quieren seguir usando KMS de forma normal.

**Pregunta.** ¿Qué tipo de clave cumple?

- A. Una clave de KMS con material generado por AWS, programando su eliminación con 7 días.
- B. Una clave de KMS con material generado por AWS, deshabilitándola cuando haga falta.
- C. Una clave de KMS con **material importado** (origen `EXTERNAL`), usando `DeleteImportedKeyMaterial` cuando haga falta.
- D. Una clave administrada por AWS (`aws/s3`).

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A** ❌ La espera mínima es de 7 días.
- **B** ❌ Deshabilitar es reversible: los datos no quedan inutilizables.
- **C** ✅ Con material importado puedes borrar el material **al instante** (o ponerle fecha de expiración), y tú guardas la copia. Si lo reimportas, todo vuelve a funcionar.
- **D** ❌ No controlas su ciclo de vida.

**Lección.** Importado = **tú** guardas la copia y puedes borrarlo **ya**. Generado por AWS = AWS garantiza la durabilidad.
</details>

### P84 · Descifrar en otra región durante una caída

**Escenario.** Una app cifra campos sensibles del lado del cliente con KMS en us-east-1 y guarda los datos en una tabla global de DynamoDB replicada a eu-west-1. Si us-east-1 cae, la app de eu-west-1 debe descifrar esos datos sin llamar a otra región.

**Pregunta.** ¿Qué solución cumple?

- A. Crear otra clave en eu-west-1 y volver a cifrar todos los datos cada noche.
- B. Usar una clave **multirregión** con su primaria en us-east-1 y una réplica en eu-west-1.
- C. Copiar la clave de us-east-1 a eu-west-1.
- D. Usar la clave administrada `aws/dynamodb`.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

- **A** ❌ Costoso y deja una ventana sin protección.
- **B** ✅ Las claves multirregión comparten ID (`mrk-…`) y material, así que lo cifrado en una región se descifra con la réplica de la otra.
- **C** ❌ Las claves de KMS no se copian ni se exportan.
- **D** ❌ Cifra en reposo dentro del servicio; no sirve para el cifrado del lado del cliente.

**Lección.** Descifrar en otra región = **clave multirregión**.
</details>

### P85 · mTLS entre microservicios de varias cuentas

**Escenario.** Una fintech tiene microservicios en cinco cuentas que deben autenticarse entre sí con mTLS usando certificados privados de corta duración, emitidos por una CA gestionada de forma central.

**Pregunta.** ¿Qué solución cumple?

- A. Certificados públicos de ACM en cada servicio.
- B. Certificados autofirmados generados por cada equipo.
- C. Una CA propia montada en EC2 con claves en CloudHSM.
- D. **AWS Private CA** en una cuenta central, compartida con las otras cuentas mediante RAM, en modo de certificados de corta duración.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

- **A** ❌ Los certificados públicos de ACM no exportan su clave privada y no están pensados para identidades internas.
- **B** ❌ Sin gestión central ni cadena de confianza común.
- **C** ❌ Mucho trabajo operativo.
- **D** ✅ CA privada administrada, compartible con RAM, con un modo pensado para certificados de corta vida.

**Lección.** Certificados privados entre cuentas = **Private CA + RAM**.
</details>

### P86 · Registros que nadie puede borrar en 7 años

**Escenario.** Un regulador financiero exige que los extractos guardados en S3 sean inalterables durante 7 años, y que **nadie**, ni siquiera el usuario root, pueda borrarlos ni acortar su retención.

**Pregunta.** ¿Qué solución cumple?

- A. S3 Object Lock en modo **governance** con retención de 7 años.
- B. Una regla de lifecycle que mueva los objetos a Glacier Deep Archive.
- C. Una bucket policy que niegue `s3:DeleteObject` a todos.
- D. S3 Object Lock en modo **compliance** con retención por defecto de 7 años, con versionado activo.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

- **A** ❌ En governance, quien tenga `s3:BypassGovernanceRetention` puede saltarse la retención.
- **B** ❌ Cambia la clase de almacenamiento, no impide borrar.
- **C** ❌ Un administrador puede cambiar la bucket policy.
- **D** ✅ En compliance nadie puede borrar ni acortar la retención antes de que venza, ni siquiera root.

**Lección.** "Nadie, ni root" = Object Lock **compliance**.
</details>

### P87 · Backups a prueba de ransomware

**Escenario.** Tras un incidente en otra empresa del sector, una cadena de retail quiere que los backups de sus bases y volúmenes no puedan ser borrados ni acortados, ni siquiera por un administrador con credenciales robadas de la cuenta de producción.

**Pregunta.** ¿Qué solución cumple MEJOR?

- A. Copiar los backups a un vault de AWS Backup en una cuenta separada, protegido con **Vault Lock en modo compliance**.
- B. Activar Vault Lock en modo governance en el vault de la cuenta de producción.
- C. Una SCP que niegue `backup:DeleteRecoveryPoint` en la cuenta de producción.
- D. Snapshots diarias con Data Lifecycle Manager en la misma cuenta.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ La cuenta separada aísla los backups de las credenciales comprometidas, y Vault Lock compliance los hace inmutables durante su retención. (AWS Backup también ofrece *logically air-gapped vaults* para este propósito.)
- **B** ❌ Governance se puede quitar con los permisos adecuados, y los backups siguen en la cuenta comprometida.
- **C** ❌ Ayuda, pero quien controle la management account puede cambiarla, y no impide acortar la retención.
- **D** ❌ Las snapshots se pueden borrar desde la misma cuenta.

**Lección.** Anti-ransomware = **cuenta aparte + Vault Lock compliance**.
</details>

### P88 · El material de claves nunca puede estar en AWS

**Escenario.** Un banco central exige que el material de sus claves **nunca** resida en infraestructura de AWS: debe quedarse en sus propios HSM. Aun así, quiere usar el cifrado SSE-KMS nativo de S3.

**Pregunta.** ¿Qué solución cumple?

- A. Claves de KMS con material importado.
- B. Un custom key store respaldado por CloudHSM.
- C. SSE-C, enviando la clave en cada petición.
- D. Un **external key store (XKS)** de KMS con un proxy XKS conectado a sus HSM.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

- **A** ❌ El material importado se guarda en los HSM de KMS.
- **B** ❌ CloudHSM también está dentro de AWS.
- **C** ❌ No es SSE-KMS, y el cliente debe enviar la clave en cada petición.
- **D** ✅ Con XKS, las operaciones criptográficas se hacen fuera de AWS, en tus HSM, y los servicios siguen usando KMS como siempre (*hold your own key*).

**Lección.** "El material nunca en AWS" = **XKS**.
</details>

### P89 · Exigir cifrado en tránsito (elige 2)

**Escenario.** Una auditoría pide garantizar que (1) ningún cliente pueda leer ni escribir en un bucket por HTTP, y (2) toda conexión a una base RDS for PostgreSQL use TLS.

**Pregunta.** ¿Qué dos acciones cumplen?

- A. Una bucket policy que niegue todo si `aws:SecureTransport` es `false`.
- B. Activar SSE-KMS por defecto en el bucket.
- C. Poner `rds.force_ssl = 1` en el parameter group de la instancia.
- D. Permitir solo el puerto 443 en el security group de la base.
- E. Instalar un certificado de ACM en la instancia RDS.

<details><summary>Ver respuesta</summary>

**Respuesta: A y C**

- **A** ✅ Rechaza cualquier petición que no llegue por TLS.
- **B** ❌ Cifra en reposo, no en tránsito.
- **C** ✅ PostgreSQL rechaza las conexiones sin TLS.
- **D** ❌ PostgreSQL no usa el 443, y un puerto no garantiza TLS.
- **E** ❌ RDS usa sus propios certificados de CA; no se instala uno de ACM.

**Lección.** Forzar TLS = **`aws:SecureTransport`** en S3 y **`rds.force_ssl`** en RDS.
</details>

---

[⬅️ Dominio anterior](04-identity-and-access-management.md) · [Índice de preguntas](README.md) · [Siguiente dominio ➡️](06-security-foundations-and-governance.md)
