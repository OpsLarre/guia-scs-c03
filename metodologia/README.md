# 🧭 Metodología: aprender con casos reales y que te cuestionen

El SCS-C03 no pregunta definiciones: te pone en una empresa con un problema y varias restricciones, y te pide **la mejor decisión**. Por eso esta metodología no busca que memorices servicios, sino que practiques **decidir y defender** decisiones de seguridad como lo harías en un trabajo real.

> Regla de oro: **una respuesta correcta con una justificación débil cuenta como error.** En el examen, la misma idea aparece con otra restricción y la intuición deja de alcanzar.

---

## 1. El ciclo de cada tema: Entender → Caso → Defensa → Verificar

Repite este ciclo con cada tema de los [dominios](../dominios/):

| Fase | Qué haces | Tiempo aprox. | Material |
|---|---|---|---|
| **1. Entender** | Lees la teoría y explicas el concepto **en voz alta** con tus palabras, sin mirar | 20 min | [dominios/](../dominios/), [conceptos profundos](../referencia/conceptos-profundos.md) |
| **2. Caso** | Resuelves un caso real con el método de 6 pasos: escenario, necesidad, elementos, restricciones, opciones, lección | 30 min | [preguntas/](../preguntas/README.md) o el [coach con IA](../skills/README.md) |
| **3. Defensa** | Alguien (una persona o la IA) **cuestiona** tu respuesta: por qué no la otra opción, qué pasa si cambia una restricción, qué evidencia lo respalda | 20 min | [Las 8 preguntas incómodas](#2-las-8-preguntas-incómodas) |
| **4. Verificar** | Confirmas en la documentación oficial lo que dudaste y anotas el error en tu [cuaderno](#5-cuaderno-de-errores) | 20 min | [recursos oficiales](../referencia/recursos-oficiales.md) |

Una sesión de 90 minutos al día con este ciclo rinde más que tres horas de lectura pasiva.

---

## 2. Las 8 preguntas incómodas

Antes de dar por buena cualquier respuesta, contesta estas preguntas. Son las que usa el [coach](../skills/README.md) para cuestionarte, y las que deberías hacerte solo cuando practiques sin IA.

1. **¿Detecta, previene, responde o notifica?** Si el enunciado pide *impedir*, todo lo que solo detecta o avisa está descartado.
2. **¿Plano de control o plano de datos?** CloudTrail ve llamadas a la API, no tráfico web. WAF ve peticiones HTTP, no cambios de configuración.
3. **¿Quién es el principal y en qué cuenta vive?** De ahí sale si aplica una SCP (tus principales) o una RCP (tus recursos frente a cualquiera), y qué lado de un acceso entre cuentas falta.
4. **¿En qué nivel actúa el control?** Organización, cuenta, identidad, recurso o sesión. La opción "más estricta" suele fallar porque actúa en el nivel equivocado.
5. **¿Es preventivo o reactivo?** Lambda y EventBridge reaccionan **después** del cambio. Las SCP, los permissions boundaries y los Hooks impiden **antes**.
6. **¿Qué restricción manda?** *Most cost-effective*, *least operational overhead*, *real time*, *no manual effort*, *across the organization*. Subraya la que decide entre dos opciones que funcionan.
7. **¿Es técnicamente posible?** SCP que lee puertos, "SG de CloudFront", copiar una clave KMS a otra región: descarta lo imposible primero.
8. **¿Qué cambiaría si…?** Si fuera otra cuenta, otra región, o pidieran lo más barato en vez de lo más rápido, ¿seguiría siendo tu respuesta?

---

## 3. Técnicas para practicar de verdad

### 3.1 Cambia una sola restricción

Toma una pregunta que ya resolviste, cambia **una** palabra y vuelve a resolverla. Es la forma más rápida de entender por qué gana cada servicio.

| Pregunta original | Cambio | Nueva respuesta |
|---|---|---|
| [P80](../preguntas/05-data-protection.md): token para Lambda, **lo más barato** | "...y debe rotarse cada 30 días" | Secrets Manager (rotación nativa) |
| [P38](../preguntas/03-infrastructure-security.md): abuso desde dos países **con alumnos legítimos allí** | "...y no hay ningún usuario legítimo en esos países" | Geo match de WAF o geo restriction de CloudFront |
| [P61](../preguntas/04-identity-and-access-management.md): rol en **otra organización** | "...en una cuenta de **la misma** organización, y hay que impedir que lo asuma cualquiera de fuera" | Lo mismo, más una SCP para tus principales o una RCP para tus recursos |
| [P86](../preguntas/05-data-protection.md): inmutable, **ni root** puede borrar | "...pero el área legal debe poder borrar por orden judicial" | Object Lock en modo governance, dando `s3:BypassGovernanceRetention` solo a legal |

### 3.2 Defiende al distractor

Por cada opción incorrecta, describe **un escenario donde sí sería la correcta**. Si no puedes, todavía no entiendes para qué sirve ese servicio. Ejemplo: en [P21](../preguntas/02-incident-response.md), la bucket policy que niega a todos sería correcta si el bucket solo lo usara la aplicación comprometida.

### 3.3 Explícalo como en una reunión

Imagina que el CISO pregunta "¿por qué no usamos X?". Responde en dos frases, sin jerga innecesaria y con el costo o el riesgo de la alternativa. Si te sale una explicación larga, el concepto todavía no está claro.

### 3.4 Del síntoma a la causa

Muchos casos del examen describen un **síntoma**, no la causa: "la instancia arranca y se termina", "el hallazgo nunca aparece", "la URL vence antes". Practica construir tu propia tabla de síntomas:

| Síntoma | Causa típica | Dónde está |
|---|---|---|
| La instancia arranca y se termina | Sin permisos KMS sobre el volumen | [P31](../preguntas/02-incident-response.md) |
| GuardDuty no ve DNS | Resolver propio por DHCP options | [P1](../preguntas/01-detection.md) |
| AccessDenied con IAM correcto | Key policy, SCP o Deny en la política del recurso | [P67](../preguntas/04-identity-and-access-management.md) |
| La sesión SSH sigue viva tras quitar la regla | Connection tracking | [P26](../preguntas/02-incident-response.md) |
| La URL prefirmada vence antes de tiempo | La credencial que la firmó expiró | [P60](../preguntas/04-identity-and-access-management.md) |

---

## 4. Casos de uso reales para practicar por dominio

Úsalos como punto de partida con el coach o con un compañero. No tienen una sola respuesta: lo valioso es **defender** la tuya con sus restricciones.

| Dominio | Caso real | La pregunta que debe incomodarte |
|---|---|---|
| 1 · Detection | Una fintech con 30 cuentas quiere saber en minutos si alguien desactiva CloudTrail, GuardDuty o Security Hub en cualquier región | ¿Quieres detectar, impedir o las dos cosas? ¿Con qué servicio impides? |
| 1 · Detection | Un hospital necesita retener logs de acceso a historias clínicas 7 años y consultarlos rápido ante una auditoría | ¿Dónde guardas, cómo lo haces inmutable y cuánto cuesta consultar 7 años? |
| 2 · Incident Response | GuardDuty marca un rol de CI/CD llamando a `CreateUser` desde una IP desconocida a las 3 a. m. | ¿Qué contienes primero sin romper los despliegues del día? |
| 2 · Incident Response | Un ransomware cifró objetos de un bucket de facturas | ¿Qué te habría salvado (versionado, Object Lock, backups) y qué haces ahora? |
| 3 · Infrastructure | Una app de e-commerce sufre scraping de precios y picos de bots en Black Friday | ¿Rate-based, Bot Control o CAPTCHA? ¿Qué pasa con los clientes reales? |
| 3 · Infrastructure | Un equipo quiere lanzar un chatbot con Bedrock que consulta pedidos de clientes | ¿Qué riesgos del OWASP Top 10 para LLM aplican y cómo mitigas cada uno? |
| 4 · IAM | Una consultora da acceso temporal a auditores externos a 5 cuentas por 2 semanas | ¿Identity Center, roles entre cuentas o usuarios IAM? ¿Cómo garantizas que expire? |
| 4 · IAM | 200 desarrolladores deben crear sus propios roles sin poder escalar privilegios | ¿Boundary, SCP o las dos? ¿Qué impide que quiten el boundary? |
| 5 · Data Protection | Un regulador exige que el banco pueda "apagar" sus datos en AWS en minutos | ¿Material importado, XKS o deshabilitar la clave? ¿Qué diferencia hay en durabilidad? |
| 5 · Data Protection | Logs de soporte con DNI y tarjetas que los desarrolladores necesitan leer | ¿Cifrar, enmascarar o borrar? ¿Quién puede ver el dato original? |
| 6 · Governance | Una empresa compra otra y debe incorporar 40 cuentas con controles mínimos desde el día 1 | ¿Control Tower, SCP, conformance packs? ¿En qué orden? |
| 6 · Governance | Seguridad quiere eliminar las contraseñas de root de 300 cuentas miembro | ¿Qué pierdes al quitarlas y cómo resuelves ese caso? |

---

## 5. Cuaderno de errores

Cada error es material de estudio. Anota **por qué** fallaste, no solo la respuesta correcta.

| Fecha | Pregunta | Mi respuesta | Correcta | Tipo de error | Regla que me llevo |
|---|---|---|---|---|---|
| | P__ | | | Lectura · Concepto · Trampa · Restricción | |

**Tipos de error**

- **Lectura:** no viste una palabra clave ("otra organización", "sin intervención humana", `mrk-`).
- **Concepto:** no sabías qué hace un servicio o una política.
- **Trampa:** caíste en una opción imposible o en el nivel equivocado.
- **Restricción:** elegiste algo que funciona, pero no lo más barato, lo más simple o lo más automático.

Si un tipo de error se repite, ya sabes qué entrenar: los de **lectura** se corrigen leyendo primero la última frase; los de **restricción**, con la técnica de [cambiar una restricción](#31-cambia-una-sola-restricción).

---

## 6. Laboratorios opcionales (con cuidado con los costos)

Ver un concepto funcionar lo fija mucho mejor. Hazlo en una **cuenta de pruebas** separada, con una alarma de AWS Budgets, y **borra todo** al terminar.

| Laboratorio | Qué compruebas | Pregunta relacionada |
|---|---|---|
| Revocar las sesiones activas de un rol de prueba y reintentar con las credenciales viejas | Que las credenciales emitidas antes quedan inválidas | [P21](../preguntas/02-incident-response.md) |
| Abrir SSH, quitar la regla del SG y ver que la sesión sigue | Connection tracking | [P26](../preguntas/02-incident-response.md) |
| Quitar de una key policy de prueba el statement de la cuenta | Que IAM deja de tener efecto sobre la clave | [P67](../preguntas/04-identity-and-access-management.md) |
| Crear un trail por CLI y revisar si es multirregión | El valor por defecto de la CLI | [P4](../preguntas/01-detection.md) |
| Data protection policy en un log group con un correo de prueba | El enmascarado y `logs:Unmask` | [P82](../preguntas/05-data-protection.md) |
| Guardrail de Bedrock con un filtro de PII y un intento de *prompt injection* | Qué bloquea y qué enmascara | [P52](../preguntas/03-infrastructure-security.md) |

> ⚠️ **No actives Shield Advanced para practicar:** tiene un compromiso mensual alto. Revisa siempre el precio y los períodos de prueba gratuitos (GuardDuty, Security Hub, Macie, Inspector) antes de activar un servicio, y desactívalo al terminar.

---

## 7. Cómo usar una IA para estudiar (sin que te engañe)

- **Pídele que te cuestione, no que te dé la respuesta.** El [coach SCS-C03](../skills/README.md) está diseñado para eso.
- **Comprométete con una respuesta antes de ver la explicación.** Si no, te convences de que "lo sabías".
- **Verifica en la documentación oficial** todo dato que vayas a usar en el examen. La IA también se equivoca y AWS cambia rápido.
- **Nunca pidas ni compartas preguntas reales del examen.** Viola el acuerdo de certificación de AWS y, además, no te enseña a razonar.

---

## 8. ¿Cómo sé que estoy listo?

- [ ] Saco **80 % o más en cada dominio** de las [100 preguntas](../preguntas/README.md) en dos intentos seguidos.
- [ ] Puedo explicar en voz alta la lección de cada [caso difícil](../casos-dificiles/README.md) sin mirar.
- [ ] Respondo las [8 preguntas incómodas](#2-las-8-preguntas-incómodas) sin dudar en casos nuevos del coach.
- [ ] Mi [cuaderno de errores](#5-cuaderno-de-errores) ya no repite el mismo tipo de error.
- [ ] Hice el examen de práctica oficial de [AWS Skill Builder](https://skillbuilder.aws/) y revisé cada fallo en la documentación.

---

[⬅️ Volver al índice](../README.md)
