# Dominio 6 · Security Foundations and Governance (P90 – P100)

> Escenarios originales escritos para practicar conceptos. No son preguntas del examen real.
> 🔥 = caso difícil: la respuesta incluye el análisis completo con el método de 6 pasos.

---

### P90 · Matching: cada pieza de AWS Config en su lugar

**Escenario.** Una organización quiere un programa de cumplimiento con AWS Config.

**Pregunta.** Empareja cada necesidad con una solución (cada solución se usa una vez): **aggregator** · **conformance pack** · **Config rules** · **Config + SSM Automation** · **Config + EventBridge/User Notifications**.

1. Corregir automáticamente un recurso que no cumple.
2. Ver en una sola cuenta el cumplimiento de todas las cuentas y regiones.
3. Desplegar un conjunto de reglas como una unidad en toda la organización.
4. Avisar a un equipo cuando algo deja de cumplir.
5. Comparar la configuración real con la deseada.

<details><summary>Ver respuesta</summary>

| Necesidad | Solución |
|---|---|
| 1 | **Config + SSM Automation** |
| 2 | **Aggregator** |
| 3 | **Conformance pack** |
| 4 | **Config + EventBridge/User Notifications** |
| 5 | **Config rules** |

**Lección.** Colección → pack · centralizar → aggregator · evaluar → rules · corregir → SSM · avisar → notificaciones. Las rules **no corrigen** por sí solas.
</details>

### P91 · 🔥 Reglas en todas las cuentas y Config activo en las nuevas (elige 2)

**Escenario.** En una organización, `org-mgmt` es la management account y `sec-tools` es **admin delegado de AWS Config** (con un aggregator). Hay que desplegar 12 reglas de Config en todas las cuentas, actuales y futuras, y activar Config automáticamente en cada cuenta nueva, minimizando el uso de la management account.

**Pregunta.** ¿Qué dos pasos cumplen?

- A. Un organization conformance pack con las 12 reglas, desplegado desde `sec-tools`.
- B. Una plantilla con las 12 reglas, desplegada con StackSets desde `sec-tools`.
- C. Un organization conformance pack con las 12 reglas, desplegado desde `org-mgmt`.
- D. Una plantilla que active Config, desplegada con StackSets *service-managed* y despliegue automático desde `org-mgmt`.
- E. Una plantilla que active Config, desplegada con StackSets desde `sec-tools`.

<details><summary>Ver respuesta</summary>

**Respuesta: A y D**

**Elementos.** `sec-tools` es admin delegado **de Config**, no de StackSets. Los conformance packs necesitan Config activo.

- **A** ✅ Los organization conformance packs se despliegan desde la management account **o el admin delegado de Config**, y se aplican a las cuentas nuevas.
- **B, E** ❌ `sec-tools` no es admin delegado de StackSets.
- **C** ❌ Funcionaría, pero existe un admin delegado justamente para no usar la management account.
- **D** ✅ StackSets *service-managed* con despliegue automático crea el recorder y el delivery channel en cada cuenta nueva.

**Lección.** Fíjate **de qué servicio** es admin delegado cada cuenta.
</details>

### P92 · Buckets mal configurados hoy y mañana

**Escenario.** Reglas de Config detectan buckets sin cifrado por defecto o con versionado desactivado en varias cuentas y regiones. Seguridad quiere corregir los que ya existen y los que aparezcan en cuentas o regiones que se agreguen después.

**Pregunta.** ¿Qué solución cumple?

- A. Un aggregator limitado a las cuentas y regiones actuales, con una Lambda que corrige.
- B. Un aggregator de toda la organización con una SCP que impida crear buckets mal configurados.
- C. Un aggregator de toda la organización, con una automatización (Lambda o SSM) que corrige los buckets no conformes.
- D. Un aggregator limitado con una SCP.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A, D** ❌ Un aggregator limitado no ve las cuentas ni regiones futuras.
- **B** ❌ Una SCP no corrige lo que ya existe y no puede evaluar todas las propiedades de un bucket.
- **C** ✅ El alcance de organización incluye lo futuro, y la automatización corrige.

**Lección.** "Actuales y futuras" = alcance de **organización**.
</details>

### P93 · 🔥 Etiqueta obligatoria con valores aprobados

**Escenario.** Finanzas exige que todo recurso tenga la etiqueta `Area` con uno de cuatro valores (`ventas`, `ops`, `ti`, `rrhh`), y que nadie pueda cambiarla a un valor distinto. Debe **impedirse**, no solo reportarse.

**Pregunta.** ¿Qué solución cumple?

- A. Una tag policy sin enforcement y una Lambda que revierta los cambios.
- B. CloudTrail, EventBridge y una Lambda que "bloquee" la creación.
- C. Una regla de Config que detecte valores inválidos y una SCP que niegue los valores fuera de la lista.
- D. Una tag policy con enforcement (`enforced_for`) para los valores, más una SCP que niegue la creación si `aws:RequestTag/Area` es nulo.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

**Necesidad.** Presencia obligatoria + valores válidos + protección contra cambios, de forma preventiva.

- **A** ❌ Sin enforcement, la tag policy solo reporta, y la Lambda llega tarde.
- **B** ❌ Cuando la Lambda corre, el recurso ya existe: solo puede remediar.
- **C** ❌ Config es detectivo, y la combinación no protege los cambios posteriores de forma consistente.
- **D** ✅ La tag policy con enforcement bloquea valores no permitidos (al crear y al cambiar), y la SCP con `Null` exige que la etiqueta exista.

**Modos de las tag policies**

| Modo | Campo | Efecto |
|---|---|---|
| Reporte (por defecto) | `tag_key` + `tag_value` | Solo informa |
| Enforcement | `enforced_for` | Bloquea valores no permitidos; **no** exige presencia |
| Etiquetas requeridas para IaC | `report_required_tag_for` | Valida despliegues de IaC |

**Lección.** Valor válido → **tag policy con enforcement**. Presencia → **SCP con `Null`**.
</details>

### P94 · Que nadie borre buckets en ninguna cuenta

**Escenario.** Un hospital con 25 cuentas quiere impedir que cualquier identidad de las cuentas miembro elimine buckets de S3, incluidas las cuentas que se creen en el futuro.

**Pregunta.** ¿Cuál es la solución MÁS escalable?

- A. Una bucket policy en cada bucket.
- B. Permissions boundaries en todos los roles.
- C. Una SCP que niegue `s3:DeleteBucket`, adjunta a la raíz de la organización.
- D. Una tag policy que proteja los buckets.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A** ❌ Bucket por bucket; no escala.
- **B** ❌ Entidad por entidad; no escala.
- **C** ✅ Cubre todas las cuentas miembro, también las futuras. (Las SCP no afectan a la management account.)
- **D** ❌ Las tag policies estandarizan etiquetas; no niegan acciones.

**Lección.** "Toda la organización, denegar" = **SCP**.
</details>

### P95 · Detectar plantillas inseguras sin frenar a nadie

**Escenario.** Los equipos despliegan CloudFormation mediante un pipeline central. Seguridad quiere enterarse de las plantillas que crean recursos fuera de estándar (por ejemplo, buckets sin cifrado), **antes** del despliegue y sin revisar cada cambio a mano.

**Pregunta.** ¿Qué solución es la MÁS eficiente?

- A. Reglas de **CloudFormation Guard** ejecutadas en el pipeline, con aviso por SNS si fallan.
- B. Ejecutar `aws cloudformation validate-template` en el pipeline.
- C. Que seguridad apruebe manualmente cada plantilla.
- D. Una flota de EC2 que procese las plantillas desde una cola SQS.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ Policy-as-code en el pipeline (shift-left), automático y con aviso.
- **B** ❌ Solo valida la sintaxis, no las reglas de seguridad.
- **C** ❌ Frena a los equipos.
- **D** ❌ Infraestructura innecesaria.

**Lección.** Validar IaC antes de desplegar = **CloudFormation Guard** (o controles proactivos con Hooks).
</details>

### P96 · 🔥 Nada de SSH abierto a internet

**Escenario.** Security Hub (CSPM) está activo en todas las cuentas y regiones de la organización, con sus controles estándar. Hoy ninguna regla de SG abre el puerto 22 a 0.0.0.0/0, y seguridad quiere un mecanismo **automático** que impida que eso cambie.

**Pregunta.** ¿Qué solución cumple?

- A. Un organization trail hacia CloudWatch Logs, con un metric filter, una alarma y un correo al equipo.
- B. Una SCP que impida crear reglas de SG con 0.0.0.0/0 en el puerto 22.
- C. Network Firewall bloqueando todo el tráfico entrante al puerto 22.
- D. Una regla de EventBridge sobre los hallazgos de Security Hub del control de SSH abierto, que invoque una Lambda que elimine la regla.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

**Restricciones.** No basta con avisar, hay que actuar sobre la **configuración** (la regla) y hay que saber qué puede hacer realmente cada servicio.

- **A** ❌ Solo avisa; la regla sigue creada.
- **B** ❌ La trampa más atractiva. **No existe una condition key** que lea el puerto o el CIDR de una regla de SG. Una SCP solo podría bloquear todas las modificaciones de SG.
- **C** ❌ Filtra tráfico, no configuración: la regla mal hecha sigue existiendo, y solo ve el tráfico que se enruta por el firewall.
- **D** ✅ Automático y aprovecha lo que ya existe. Hay una ventana de segundos entre la creación y el borrado, pero es la única opción que actúa sobre la regla y **se puede implementar**.

**Si las opciones fueran libres (en capas):** SCP que solo permita modificar SG a un rol de despliegue + validación previa con Guard o Hooks + Firewall Manager (*content audit*) para lo que se escape.

**Lección.** "SCP que lee puertos" = trampa.
</details>

### P97 · Solo software aprobado en las instancias

**Escenario.** En la cuenta de desarrollo, los equipos lanzan EC2 con software no aprobado. Seguridad quiere que solo puedan lanzar instancias a partir de configuraciones aprobadas, sin darles permisos amplios de EC2.

**Pregunta.** ¿Qué solución cumple?

- A. Compartir una plantilla de CloudFormation con las AMIs aprobadas.
- B. Un portafolio de **Service Catalog** con productos de EC2 basados en AMIs aprobadas, y acceso de los desarrolladores solo al portafolio.
- C. Una regla de EventBridge sobre `RunInstances` que instale el software aprobado con Run Command.
- D. Desplegar las AMIs desde la management account con StackSets.

<details><summary>Ver respuesta</summary>

**Respuesta: B**

- **A** ❌ Nada impide lanzar otras AMIs.
- **B** ✅ Los desarrolladores solo lanzan lo aprobado, y Service Catalog usa su propio *launch role* para crear los recursos.
- **C** ❌ Actúa después del lanzamiento y no quita lo no aprobado.
- **D** ❌ Usa la management account y no restringe nada.

**Lección.** "Solo productos aprobados" = **Service Catalog**.
</details>

### P98 · Un perímetro de datos para toda la organización

**Escenario.** Una aseguradora quiere garantizar que sus buckets de S3 y sus claves KMS, en todas las cuentas miembro, solo sean accesibles por identidades de **su** organización, aunque algún equipo escriba por error una bucket policy que permita a una cuenta externa. Los servicios de AWS que actúan en su nombre deben seguir funcionando.

**Pregunta.** ¿Qué solución cumple?

- A. Una SCP que niegue el acceso a S3 y KMS fuera de la organización.
- B. IAM Access Analyzer con revisión semanal de los hallazgos.
- C. Una **RCP** que niegue las acciones de S3 y KMS cuando `aws:PrincipalOrgID` no sea el de la organización, con una excepción para los principales de servicio de AWS.
- D. Macie en todas las cuentas.

<details><summary>Ver respuesta</summary>

**Respuesta: C**

- **A** ❌ Las SCP limitan a **tus** principales; no controlan lo que un principal externo hace con tus recursos.
- **B** ❌ Detecta, pero no impide.
- **C** ✅ Las RCP fijan el máximo de lo que **cualquier** principal puede hacer con los recursos de tus cuentas miembro, aunque la política del recurso diga otra cosa. (No afectan a la management account ni a los service-linked roles.)
- **D** ❌ Macie clasifica datos; no controla accesos.

**Lección.** Tus principales → **SCP**. Tus recursos frente a cualquiera → **RCP**.
</details>

### P99 · Configuraciones base que no se puedan desactivar

**Escenario.** Una empresa quiere que en toda su organización las instancias nuevas exijan IMDSv2 y que nadie pueda compartir públicamente AMIs ni snapshots de EBS, de forma que la configuración se mantenga aunque AWS publique APIs nuevas y sin escribir políticas de denegación acción por acción.

**Pregunta.** ¿Qué solución cumple?

- A. **Declarative policies** de Organizations para EC2 (metadatos de instancia, bloqueo de acceso público a imágenes y a snapshots).
- B. SCP que nieguen cada API que permite compartir AMIs y snapshots.
- C. Reglas de Config con remediación automática.
- D. Una Lambda diaria que revise y corrija las configuraciones.

<details><summary>Ver respuesta</summary>

**Respuesta: A**

- **A** ✅ Las declarative policies fijan la configuración del servicio de forma duradera: se aplica en el plano de control y se mantiene aunque aparezcan APIs o funcionalidades nuevas.
- **B** ❌ Hay que mantenerlas acción por acción, y una API nueva podría quedar fuera.
- **C, D** ❌ Corrigen después; no impiden.

**Lección.** Configuración base duradera para EC2/VPC/EBS = **declarative policies**.
</details>

### P100 · Sin contraseñas de root en las cuentas miembro

**Escenario.** Una organización con 200 cuentas miembro quiere eliminar las credenciales de root de todas ellas para no tener que custodiarlas. Le preocupa un caso: una bucket policy mal escrita que niega el acceso a todos, que antes solo se podía arreglar con root.

**Pregunta.** ¿Qué solución cumple?

- A. Guardar las contraseñas de root en una caja fuerte con MFA físico y rotarlas cada año.
- B. Una SCP que niegue todo al usuario root.
- C. Abrir un caso de soporte cada vez que una bucket policy bloquee el acceso.
- D. Activar el **acceso root centralizado**, eliminar las credenciales de root de las cuentas miembro y, cuando haga falta, usar `sts:AssumeRoot` con la tarea `S3UnlockBucketPolicy` desde la management account o el admin delegado de IAM.

<details><summary>Ver respuesta</summary>

**Respuesta: D**

- **A** ❌ Mantiene las credenciales que se quieren eliminar.
- **B** ❌ Limita a root, pero no resuelve cómo arreglar la bucket policy.
- **C** ❌ Lento y dependiente de terceros.
- **D** ✅ Root centralizado permite borrar las credenciales y ejecutar tareas privilegiadas puntuales con sesiones cortas, como desbloquear una bucket policy (o una política de cola SQS) que niega a todos.

**Lección.** Root en cuentas miembro = **acceso root centralizado** + `sts:AssumeRoot`.
</details>

---

[⬅️ Dominio anterior](05-data-protection.md) · [Índice de preguntas](README.md)
