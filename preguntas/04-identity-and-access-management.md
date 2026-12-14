# Dominio 4 · Identity and Access Management (P54 – P73)

> Escenarios originales escritos para practicar conceptos. No son preguntas del examen real.
> 🔥 = caso difícil: la respuesta incluye el análisis completo con el método de 6 pasos.

---

### P54 · 🔥 La Lambda que no puede leer sus archivos

**Escenario.** Una Lambda que genera reportes debe leer archivos de un bucket de la misma cuenta. Alguien escribió esta bucket policy y la función recibe `AccessDenied`:

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "lambda.amazonaws.com" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::reportes-finanzas",
  "Condition": { "ArnLike": { "aws:SourceArn": "arn:aws:lambda:us-east-1:111122223333:function:generar-reporte" } }
}
```

**Pregunta.** En el contexto del examen, ¿qué cambio corrige el error principal de la política?

- A. Cambiar `Resource` a `arn:aws:s3:::reportes-finanzas/*`.
- B. Cambiar la acción a `s3:GetObject*` y agregar `s3:GetBucket*`.
- C. Quitar la condición y usar `"AWS": "<ARN de la función>"` como principal.
- D. Usar el ARN de la función como `Resource` y `s3.amazonaws.com` como principal.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

**Elementos.** Una acción de **objeto** (`GetObject`) contra un recurso de **bucket**. Ese es el error.

- **A** ✅ La acción y el recurso por fin coinciden.
- **B** ❌ Más permisos, mismo error de recurso.
- **C** ❌ Una función no es un principal IAM, y el recurso sigue mal.
- **D** ❌ Invierte la lógica: eso sería "S3 invoca a Lambda", y va en la política de la función.

**Matiz: "correcta, pero no suficiente".** En la vida real, Lambda firma con su **rol de ejecución**, no como `lambda.amazonaws.com`. En la misma cuenta basta con dar `s3:GetObject` sobre `bucket/*` al rol. Entre cuentas, rol más bucket policy con el **ARN del rol**.

**Lección.** `bucket` ≠ `bucket/*`.
</details>

### P55 · 🔥 Ordering: Identity Center con un IdP externo

**Escenario.** Una empresa quiere que sus empleados entren a AWS con las credenciales de su IdP corporativo (SAML 2.0) a través de IAM Identity Center.

**Pregunta.** De esta lista, elige y ordena **3** pasos:

- Crear un rol IAM con una trust policy hacia el "endpoint de API" del IdP.
- Configurar el IdP externo como fuente de identidad en Identity Center.
- Activar el aprovisionamiento automático (SCIM) en el IdP.
- Descargar la metadata SAML de Identity Center y cargarla en el IdP.
- Obtener la metadata SAML que genera el IdP.
- Activar el aprovisionamiento automático (SCIM) en Identity Center.

<details><summary>Ver respuesta</summary>

**Respuesta:** 1) Metadata de Identity Center → IdP · 2) Metadata del IdP · 3) Configurar el IdP como fuente de identidad.

- **Rol IAM hacia el IdP** ❌ Es federación SAML directa con IAM, y referenciaría un proveedor SAML, no un "endpoint". Identity Center crea los roles a partir de los permission sets.
- **SCIM** ❌ Es útil pero **opcional**, y necesita **dos** pasos (en Identity Center y en el IdP). Con tres espacios, no cabe junto con el intercambio de metadata, que sí es obligatorio.

**Lección.** Primero el **intercambio de metadata**, luego la **configuración** y SCIM al final, si hay espacio.
</details>

### P56 · Amazon Q Developer para todos los desarrolladores

**Escenario.** Una consultora quiere dar a sus 300 desarrolladores acceso a Amazon Q Developer Pro, gestionado de forma central con las identidades de sus empleados.

**Pregunta.** ¿Qué solución cumple?

- A. Crear un identity pool de Cognito para Q Developer.
- B. Configurar Q Developer como *AWS managed application* en Cognito.
- C. Usar IAM Identity Center y suscribir a usuarios o grupos a Q Developer como *AWS managed application*.
- D. Crear un identity pool en Identity Center para Q Developer.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A** ❌ Cognito es para los usuarios finales de **tus** aplicaciones.
- **B** ❌ "AWS managed application" es un concepto de Identity Center, no de Cognito.
- **C** ✅ Identidad de empleados de forma central, con suscripciones por usuario o grupo.
- **D** ❌ Los identity pools son de Cognito.

**Lección.** Empleados → **Identity Center**. Usuarios de tu app → **Cognito**.
</details>

### P57 · Un grupo que entra a todas las cuentas menos a una

**Escenario.** Identity Center usa el Active Directory corporativo como fuente de identidad, y la sincronización funciona. El grupo `Plataforma` entra sin problemas a 11 cuentas, pero no a la cuenta `pagos-prod`, que sí pertenece a la organización.

**Pregunta.** ¿Cuál es la causa más probable?

- A. `pagos-prod` no está dentro de ninguna OU.
- B. Un permissions boundary aplicado a la cuenta `pagos-prod` niega el acceso.
- C. El grupo no se sincronizó desde el AD.
- D. El grupo no está asignado a `pagos-prod` con un permission set.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

- **A** ❌ Toda cuenta está al menos en la raíz, y la OU no impide asignar acceso.
- **B** ❌ Los boundaries se aplican a usuarios y roles, no a cuentas.
- **C** ❌ Funciona en las otras 11 cuentas, así que está sincronizado.
- **D** ✅ El acceso se define por **grupo o usuario + permission set + cuenta**. Sin esa asignación, no hay acceso a esa cuenta.

**Lección.** Identity Center asigna acceso **cuenta por cuenta**.
</details>

### P58 · El permission set que no se puede asignar

**Escenario.** Un administrador creó un permission set con una política administrada por AWS y una **customer managed policy** llamada `LecturaLogsCentral`. Al asignarlo a un grupo en cinco cuentas, el aprovisionamiento falla en cuatro de ellas.

**Pregunta.** ¿Cómo se resuelve?

- A. Dividir las políticas en dos permission sets.
- B. Crear la política `LecturaLogsCentral`, con ese mismo nombre (y ruta), en cada cuenta destino.
- C. Resolver los conflictos lógicos entre las dos políticas.
- D. Convertir la customer managed policy en inline dentro del permission set de la management account.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

- **A, C** ❌ No atacan la causa.
- **B** ✅ Identity Center referencia la customer managed policy **por nombre**, y debe existir en cada cuenta donde se aprovisiona.
- **D** ❌ Una política inline del permission set funcionaría, pero cambia el diseño y no explica el error.

**Lección.** CMP en un permission set = **mismo nombre en cada cuenta**.
</details>

### P59 · Longitud mínima de contraseña en dos mundos (elige 2)

**Escenario.** Una auditoría detectó que no se exige una longitud mínima de contraseña. Los empleados entran a AWS federados con un Active Directory on-prem, y los clientes entran a una app propia con un user pool de Cognito.

**Pregunta.** ¿Qué dos acciones cumplen?

- A. Configurar la política de contraseñas del user pool de Cognito.
- B. Configurar la política de contraseñas de la cuenta en IAM.
- C. Configurar la política de contraseñas del AD on-prem.
- D. Una SCP que exija una longitud mínima en IAM y en Cognito.
- E. Una política IAM con una condición de longitud mínima.

<details><summary>Ver respuesta</summary>

**Respuesta: A y C**

- **A** ✅ Cognito autentica a sus usuarios con su propia política.
- **B** ❌ Los empleados federados se autentican en el AD, no con contraseñas de IAM.
- **C** ✅ Es quien autentica a los empleados.
- **D, E** ❌ Las SCP y las políticas IAM no controlan contraseñas.

**Lección.** La política de contraseñas vive en **quien autentica**.
</details>

### P60 · El enlace de descarga que vence antes de tiempo

**Escenario.** Un script en EC2 genera, con el instance profile, URLs prefirmadas de S3 con vigencia de 1 hora para que los clientes descarguen sus estados de cuenta. Algunos enlaces dejan de funcionar a los 20 minutos. Solo se permiten credenciales temporales.

**Pregunta.** ¿Qué cambio asegura la hora completa?

- A. Que el script asuma un rol con `s3:GetObject` en cada ejecución y firme con esas credenciales recién emitidas.
- B. Dar `s3:GetObject` a todos en la bucket policy.
- C. Embeber en el script las access keys de un usuario IAM.
- D. Aumentar la duración máxima de sesión del rol de la instancia.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ Una URL prefirmada vence cuando vence la credencial que la firmó, lo que ocurra primero. Con credenciales recién emitidas y de duración conocida, la URL dura lo que debe.
- **B** ❌ Hace público el bucket.
- **C** ❌ Son credenciales de largo plazo, prohibidas por la política.
- **D** ❌ Las credenciales del instance profile se rotan solas; no controlas en qué momento de su vida firmaste.

**Lección.** URL prefirmada = vive lo que vive **su credencial**.
</details>

### P61 · 🔥 Entrar a una cuenta de otra organización (elige 2)

**Escenario.** Un usuario IAM de la empresa A necesita leer reportes en una cuenta de la empresa B, que pertenece a **otra** organización de AWS. Se decidió usar un rol.

**Pregunta.** ¿Qué dos elementos son obligatorios?

- A. Un rol en la cuenta de B cuya trust policy permita al usuario (o a la cuenta) de A.
- B. Que las SCP de la organización de B permitan `sts:AssumeRole` al usuario de A.
- C. Una política en el usuario de A que permita `sts:AssumeRole` sobre el ARN del rol de B.
- D. "Establecer una relación de confianza" entre las dos organizaciones en Organizations.
- E. Un rol en la cuenta de A con permiso `sts:AssumeRole`.

<details><summary>Ver respuesta</summary>

**Respuesta: A y C**

**Restricciones.** Una política de identidad solo se adjunta a identidades de **su propia** cuenta, y la confianza se define en la **trust policy** del rol.

- **A** ✅ El lado de destino: STS valida la petición contra la trust policy.
- **B** ❌ Trampa clásica. Las SCP solo gobiernan a los principales **de su propia organización**, y la llamada la origina un usuario externo. Para limitar lo que los externos hacen con tus recursos existen las **RCP**.
- **C** ✅ El lado de origen: el usuario necesita permiso para llamar a `AssumeRole`.
- **D** ❌ No existe ese mecanismo.
- **E** ❌ El rol debe estar donde están los recursos.

**Lección.** Entre cuentas = **trust policy** (destino) + **`sts:AssumeRole`** (origen).
</details>

### P62 · El proveedor que entra a las cuentas de todos sus clientes

**Escenario.** Una plataforma de monitoreo de costos asume un rol en la cuenta de cada cliente para leer datos de facturación. Un cliente creó ese rol con una trust policy que confía en la cuenta del proveedor, **sin** ninguna condición.

**Pregunta.** ¿Cuál es el riesgo principal?

- A. El proveedor no podrá asumir el rol sin un external ID.
- B. Otro cliente del proveedor podría registrar el ARN del rol de este cliente en la plataforma y hacer que el proveedor lea sus datos.
- C. Las credenciales temporales durarán más de 12 horas.
- D. El proveedor podrá modificar las SCP del cliente.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

- **A** ❌ Sin la condición, el proveedor sí puede asumir el rol.
- **B** ✅ Es el problema del *confused deputy*. Se mitiga con una condición `sts:ExternalId` con un valor único por cliente, generado por el proveedor.
- **C** ❌ No tiene relación.
- **D** ❌ Un rol en una cuenta miembro no modifica SCP.

**Lección.** Proveedor externo que asume tu rol = **`sts:ExternalId`**.
</details>

### P63 · Que los desarrolladores creen roles sin escalar privilegios

**Escenario.** En una cuenta de innovación, los desarrolladores deben poder crear sus propios roles para Lambda, pero ninguno de esos roles puede tener más permisos que un máximo que definió seguridad.

**Pregunta.** ¿Qué solución cumple de forma preventiva?

- A. Permitir `iam:CreateRole` solo si el rol se crea con la política de máximo como permissions boundary (condición `iam:PermissionsBoundary`).
- B. Una SCP con la lista de permisos permitidos.
- C. IAM Access Analyzer con revisión semanal de los roles nuevos.
- D. Una Lambda que compare los permisos de cada rol nuevo y lo borre si se excede.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ Ningún rol nace sin el techo, y el desarrollador no puede quitarlo (también se le niega borrar o cambiar el boundary).
- **B** ❌ Una SCP limita a **toda** la cuenta, no a los roles que crean los desarrolladores.
- **C, D** ❌ Son reactivas.

**Lección.** Techo para lo que crean otros = **permissions boundary** obligatorio.
</details>

### P64 · Las instancias dejaron de leer la cola (elige 2)

**Escenario.** Después de un "cambio menor" de permisos, unas EC2 ya no pueden leer mensajes de una cola SQS. Hay que diagnosticar sin romper el mínimo privilegio.

**Pregunta.** ¿Qué dos verificaciones corresponden?

- A. Confirmar que la access key del rol esté activa.
- B. Revisar que la política de la cola no tenga un Deny explícito que afecte al rol.
- C. Adjuntar `AmazonSQSFullAccess` al rol para probar.
- D. Revisar que la política del rol permita `sqs:ReceiveMessage` sobre la cola.
- E. Asignar un dispositivo MFA al rol.

<details><summary>Ver respuesta</summary>

**Respuesta: B y D**

- **A** ❌ Los roles no tienen access keys.
- **B** ✅ Un Deny explícito en cualquier política gana.
- **C** ❌ Viola el mínimo privilegio.
- **D** ✅ El rol debe permitir la acción sobre ese recurso.
- **E** ❌ No aplica a un rol de instancia.

**Lección.** Diagnóstico = **Deny explícito** + permisos del rol (+ SCP y boundaries).
</details>

### P65 · Dispositivos IoT que se hacen pasar por otros (elige 2)

**Escenario.** Las políticas de AWS IoT Core de unas cerraduras inteligentes permiten publicar y suscribirse a temas construidos con `${iot:ClientId}`. Se descubrió un firmware alterado que se conecta con el client ID de otras cerraduras para leer sus temas.

**Pregunta.** ¿Qué dos cambios lo evitan?

- A. Rotar los certificados de todos los dispositivos.
- B. Exigir que cada dispositivo use su nombre de *thing* como client ID.
- C. Usar `${iot:ClientId}` también en las políticas de Subscribe.
- D. Construir las políticas con `${iot:Connection.Thing.ThingName}`.
- E. Desactivar las sesiones persistentes.

<details><summary>Ver respuesta</summary>

**Respuesta: B y D**

- **A, E** ❌ No atacan la causa.
- **B** ✅ Alinea el client ID con el thing registrado.
- **C** ❌ Sigue confiando en un dato que controla el cliente.
- **D** ✅ AWS obtiene el thing a partir del **certificado** con el que se conectó, así que el dispositivo no puede falsificarlo.

**Lección.** Nunca construyas permisos con datos que envía el cliente.
</details>

### P66 · 🔥 Compartir un pool de IPAM solo con ciertas personas

**Escenario.** La cuenta de redes quiere compartir un pool de IPAM con la cuenta de desarrollo usando AWS RAM, con mínimo privilegio: dentro de desarrollo, solo el rol `EquipoRed` debe poder asignar CIDR desde el pool.

**Pregunta.** ¿Qué solución cumple?

- A. Una customer managed permission de RAM con acciones de escritura y una condición `aws:PrincipalTag` para el rol.
- B. Una SCP en desarrollo y una política basada en recursos en el pool.
- C. Compartir con la AWS managed permission de RAM y, en desarrollo, dar los permisos de IPAM solo al rol `EquipoRed` con IAM.
- D. Una customer managed permission con acceso total y una política de VPC endpoint.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

**Necesidad.** Compartir el recurso **y** limitar qué identidades de la cuenta destino lo usan.

- **A** ❌ Parece la más estricta y es la más tentadora. Pero RAM concede acceso **a la cuenta**: un permiso de RAM no sirve para elegir principales concretos de la cuenta consumidora por sus etiquetas.
- **B** ❌ Una SCP es un techo para toda la cuenta; no concede accesos concretos.
- **C** ✅ RAM da el acceso a la cuenta, y dentro de ella **IAM** decide qué identidades lo usan.
- **D** ❌ Acceso total contradice el mínimo privilegio, y una endpoint policy solo afecta al tráfico de ese endpoint.

**Lección.** RAM le abre la puerta **a la empresa**; IAM decide **qué empleados** entran.
</details>

### P67 · 🔥 KMS dice que no aunque IAM dice que sí (elige 2)

**Escenario.** En una cuenta miembro, una aplicación en EC2 descifra datos con una clave KMS administrada por el cliente (key policy por defecto, rotación automática activa). Un lunes empieza a recibir `AccessDenied`, aunque la política IAM del rol no cambió.

**Pregunta.** ¿Qué dos causas lo explican?

- A. Una SCP aplicada a la OU de la cuenta empezó a negar acciones de KMS.
- B. La rotación automática cambió el material y los datos viejos ya no se descifran.
- C. Alguien editó la key policy y quitó el statement que habilita a la cuenta a dar permisos con IAM.
- D. Organizations aplicó una "política IAM" a la cuenta.
- E. La key policy le dio `kms:RevokeGrant` al administrador.

<details><summary>Ver respuesta</summary>

**Respuesta: A y C**

**Restricción.** Un Deny explícito en cualquier capa gana, y en KMS la **key policy** es la fuente principal de autorización.

- **A** ✅ La SCP es el techo de la cuenta.
- **B** ❌ La rotación conserva el ID y el material anterior para descifrar.
- **C** ✅ Sin el statement `"Principal": {"AWS": "arn:aws:iam::<cuenta>:root"}`, las políticas IAM no tienen efecto sobre la clave.
- **D** ❌ Organizations aplica SCP y RCP, no "políticas IAM" a cuentas.
- **E** ❌ Dar un permiso de administración no le quita acceso a nadie.

**Lección.** Para KMS: **SCP/RCP → key policy → IAM → grants**. IAM correcto no basta.
</details>

### P68 · Servidores on-prem sin access keys

**Escenario.** Un laboratorio tiene servidores Linux en su datacenter que suben resultados a S3 cada noche. Hoy usan access keys de un usuario IAM guardadas en un archivo. La empresa ya emite certificados X.509 a sus servidores desde su propia CA y quiere eliminar las credenciales de largo plazo.

**Pregunta.** ¿Qué solución cumple?

- A. Rotar las access keys cada 30 días con Secrets Manager.
- B. Registrar los servidores como usuarios en IAM Identity Center.
- C. **IAM Roles Anywhere**: un trust anchor con la CA de la empresa, un perfil y un rol que confíe en `rolesanywhere.amazonaws.com`.
- D. Un identity pool de Cognito con acceso no autenticado.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A** ❌ Siguen siendo credenciales de largo plazo.
- **B** ❌ Identity Center es para personas.
- **C** ✅ El servidor presenta su certificado y recibe credenciales temporales del rol. El trust anchor puede ser una CA propia o AWS Private CA.
- **D** ❌ Inseguro, y pensado para usuarios de aplicaciones.

**Lección.** Cargas fuera de AWS sin access keys = **Roles Anywhere**.
</details>

### P69 · Permisos finos dentro de una aplicación SaaS

**Escenario.** Una startup construye una app de documentos colaborativos. Las reglas son del tipo "un usuario puede editar un documento si es su dueño o si pertenece al equipo del documento", y quieren gestionarlas de forma central, fuera del código, y auditar las decisiones. Los usuarios inician sesión con Cognito.

**Pregunta.** ¿Qué solución cumple?

- A. Crear una política IAM por usuario final.
- B. Mapear grupos de Cognito a roles IAM y decidir con esos roles.
- C. Un Lambda authorizer con las reglas escritas en el código.
- D. **Amazon Verified Permissions** con políticas en Cedar y Cognito como fuente de identidad.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

- **A** ❌ No escala, e IAM autoriza llamadas a AWS, no acciones dentro de tu app.
- **B** ❌ Demasiado grueso para reglas por documento.
- **C** ❌ Las reglas quedan dentro del código, justo lo que se quiere evitar.
- **D** ✅ Autorización fina dentro de la app, con políticas centralizadas y decisiones auditables.

**Lección.** Autorización **dentro de tu app** = **Verified Permissions** (Cedar).
</details>

### P70 · Un permiso para 30 proyectos

**Escenario.** Una agencia tiene 30 equipos de proyecto y crea proyectos nuevos cada mes. Cada desarrollador solo debe poder iniciar y detener las EC2 de **su** proyecto. Los roles y las instancias ya tienen la etiqueta `Proyecto`. Quieren dejar de editar políticas cada vez que nace un proyecto.

**Pregunta.** ¿Qué solución cumple?

- A. Una política por proyecto, con los ARN de sus instancias.
- B. Una sola política que permita las acciones si `aws:ResourceTag/Proyecto` coincide con `${aws:PrincipalTag/Proyecto}`.
- C. Un permissions boundary distinto por proyecto.
- D. Una OU y una SCP por proyecto.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

- **A** ❌ Es RBAC clásico: hay que tocar políticas con cada proyecto e instancia nueva.
- **B** ✅ **ABAC**: el permiso se calcula comparando atributos, así que un proyecto nuevo no requiere cambios en la política.
- **C** ❌ Los boundaries no conceden permisos, y seguiría siendo uno por proyecto.
- **D** ❌ Desproporcionado: las SCP son techos por cuenta.

**Lección.** Escalar sin editar políticas = **ABAC** con etiquetas.
</details>

### P71 · ¿Qué está compartido fuera de la organización?

**Escenario.** Tras una fusión, el CISO quiere una lista continua de buckets, claves KMS, roles y colas que permitan acceso a principales **fuera** de la organización, y que se actualice sola cuando cambien las políticas.

**Pregunta.** ¿Qué solución cumple?

- A. **IAM Access Analyzer** con un analizador de acceso externo que use la organización como zona de confianza.
- B. El IAM Policy Simulator ejecutado sobre cada recurso.
- C. La regla de Config `s3-bucket-public-read-prohibited`.
- D. Trusted Advisor con el chequeo de permisos de buckets.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ Analiza las políticas basadas en recursos y genera un hallazgo por cada acceso desde fuera de la zona de confianza, de forma continua.
- **B** ❌ Prueba políticas una por una y a mano.
- **C** ❌ Solo detecta buckets públicos, no los compartidos con cuentas concretas, y no cubre otros servicios.
- **D** ❌ Cobertura limitada y sin la organización como zona de confianza.

**Lección.** Acceso externo = **Access Analyzer** (zona de confianza = cuenta u organización).
</details>

### P72 · Cada usuario de la app, solo su carpeta

**Escenario.** Una app móvil de fitness permite subir fotos de progreso directamente a S3. Los usuarios inician sesión con un user pool de Cognito. Cada usuario solo debe poder escribir y leer en su propio prefijo del bucket.

**Pregunta.** ¿Qué solución cumple?

- A. Crear un usuario IAM por cada cliente.
- B. Un único rol compartido con acceso a todo el bucket y validar el prefijo en la app.
- C. Usar IAM Identity Center para los usuarios de la app.
- D. Un identity pool de Cognito cuyo rol autenticado limite el recurso a `bucket/${cognito-identity.amazonaws.com:sub}/*`.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

- **A** ❌ No escala y crea credenciales de largo plazo.
- **B** ❌ Si la app falla o la manipulan, un usuario accede a todo.
- **C** ❌ Identity Center es para empleados.
- **D** ✅ El identity pool entrega credenciales temporales, y la variable de política aísla a cada usuario en su prefijo.

**Lección.** User pool = autenticación. **Identity pool** = credenciales AWS por usuario.
</details>

### P73 · ¿Qué puede hacer realmente esta sesión?

**Escenario.** Un rol tiene una política de identidad que permite `s3:*` sobre el bucket `datos` y sus objetos. El rol tiene un permissions boundary que solo permite `s3:GetObject` y `s3:ListBucket`. Un usuario asume el rol con una session policy que permite `s3:GetObject` y `s3:PutObject`. No hay SCP ni políticas de recurso que nieguen.

**Pregunta.** ¿Qué acciones puede hacer esa sesión sobre el bucket?

- A. `s3:*`.
- B. `s3:GetObject` y `s3:PutObject`.
- C. Solo `s3:GetObject`.
- D. `s3:GetObject` y `s3:ListBucket`.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- El permiso efectivo es la **intersección** de la política de identidad, el boundary y la session policy.
- `s3:*` ∩ {Get, List} ∩ {Get, Put} = **{Get}**.
- **A** ❌ Ignora los techos. **B** ❌ El boundary no permite `PutObject`. **D** ❌ La session policy no permite `ListBucket`.

**Lección.** Boundaries y session policies **solo recortan**.
</details>

---

[⬅️ Dominio anterior](03-infrastructure-security.md) · [Índice de preguntas](README.md) · [Siguiente dominio ➡️](05-data-protection.md)
