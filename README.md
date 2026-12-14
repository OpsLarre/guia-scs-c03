# 🛡️ Guía de estudio en español: AWS Certified Security – Specialty (SCS-C03)

Guía **gratuita y en español** para preparar el examen **AWS Certified Security – Specialty (SCS-C03)**, la versión vigente desde el 2 de diciembre de 2025. Es el material con el que preparé el examen, ordenado para que te sirva a ti.

Incluye:

- **La guía oficial del examen** explicada en español, con un archivo por dominio.
- **100 preguntas de práctica originales**, con la explicación de cada opción y una lección corta.
- **17 casos difíciles** marcados con 🔥, donde la opción más tentadora es la incorrecta.
- **Una metodología de estudio** basada en casos reales y en preguntas que cuestionan tu razonamiento.
- **Un coach con IA** (skill para Claude y prompt para cualquier IA) que te plantea casos nuevos y te obliga a defender cada decisión.
- **Material de referencia**: conceptos profundos, palabras gatillo, trampas recurrentes y servicios en alcance.

> ⚠️ **Material no oficial.** No está afiliado a AWS ni contiene preguntas del examen real: todas las preguntas son escenarios escritos para practicar conceptos. Ante cualquier duda técnica, manda la **documentación oficial** ([recursos](referencia/recursos-oficiales.md)). AWS cambia sus servicios con frecuencia, así que confirma lo importante allí.

---

## 📂 Estructura del repositorio

```
.
├── README.md                     ← estás aquí
├── dominios/
│   ├── 01-detection.md                          (16 %)
│   ├── 02-incident-response.md                  (14 %)
│   ├── 03-infrastructure-security.md            (18 %)
│   ├── 04-identity-and-access-management.md     (20 %)
│   ├── 05-data-protection.md                    (18 %)
│   └── 06-security-foundations-and-governance.md (14 %)
├── preguntas/
│   ├── README.md                 ← índice, tabla de control y clave de respuestas
│   └── 01 … 06 (un archivo por dominio, 100 preguntas en total)
├── casos-dificiles/
│   └── README.md                 ← los 17 casos 🔥 y su lección
├── metodologia/
│   └── README.md                 ← cómo estudiar con casos reales y preguntas que cuestionan
├── skills/
│   ├── README.md                 ← cómo instalar y usar el coach
│   ├── scs-c03-coach/SKILL.md    ← skill para Claude
│   └── prompt-coach-scs-c03.md   ← el mismo coach para pegar en otras IAs
└── referencia/
    ├── el-examen.md              ← formato, perfil, pesos, cambios C02 → C03
    ├── conceptos-profundos.md
    ├── palabras-gatillo.md
    ├── trampas-recurrentes.md
    ├── servicios-en-alcance.md
    └── recursos-oficiales.md
```

## 🗺️ Por dónde empezar

| Si quieres… | Ve a… |
|---|---|
| Saber **cómo** estudiar | [metodologia/](metodologia/README.md) |
| Entender el examen (formato, pesos, novedades) | [referencia/el-examen.md](referencia/el-examen.md) |
| Estudiar un dominio | [dominios/](dominios/) |
| Practicar con preguntas | [preguntas/](preguntas/README.md) |
| Ir directo a las trampas más duras | [casos-dificiles/](casos-dificiles/README.md) |
| Practicar con un coach de IA que te cuestione | [skills/](skills/README.md) |
| Repasar la noche anterior | [palabras-gatillo](referencia/palabras-gatillo.md) + [trampas](referencia/trampas-recurrentes.md) |
| Entender el "por qué" de fondo | [conceptos-profundos](referencia/conceptos-profundos.md) |

## 📊 Dominios del examen

| # | Dominio | Peso | Teoría | Preguntas | Novedades C03 |
|---|---|---|---|---|---|
| 1 | Detection | 16 % | [01-detection.md](dominios/01-detection.md) | [P1–P20](preguntas/01-detection.md) | Security Lake, Route 53 Resolver logs |
| 2 | Incident Response | 14 % | [02-incident-response.md](dominios/02-incident-response.md) | [P21–P34](preguntas/02-incident-response.md) | Validar hallazgos, FIS, Resilience Hub |
| 3 | Infrastructure Security | 18 % | [03-infrastructure-security.md](dominios/03-infrastructure-security.md) | [P35–P53](preguntas/03-infrastructure-security.md) | **IA generativa (OWASP LLM)**, OCSF, Verified Access |
| 4 | **Identity and Access Management** | **20 %** | [04-identity-and-access-management.md](dominios/04-identity-and-access-management.md) | [P54–P73](preguntas/04-identity-and-access-management.md) | Verified Permissions, Roles Anywhere |
| 5 | Data Protection | 18 % | [05-data-protection.md](dominios/05-data-protection.md) | [P74–P89](preguntas/05-data-protection.md) | Material importado vs AWS, enmascarado, Private CA |
| 6 | Security Foundations and Governance | 14 % | [06-security-foundations-and-governance.md](dominios/06-security-foundations-and-governance.md) | [P90–P100](preguntas/06-security-foundations-and-governance.md) | RCP, declarative policies, root centralizado |

**Datos rápidos:** 65 preguntas (50 puntuadas + 15 sin puntuar) · 170 minutos · 750/1000 para aprobar · puntuación compensatoria · sin penalización por error · tipos: opción múltiple, respuesta múltiple, **ordering** y **matching**.

---

## 🧠 Método para responder

Para cada pregunta de práctica, responde en este orden (es el formato de los [casos difíciles](casos-dificiles/README.md)):

1. **Escenario**: explica con tus palabras qué está pasando.
2. **Necesidad**: qué hay que lograr realmente.
3. **Elementos del problema**: lista breve de servicios, cuentas y datos.
4. **Restricciones**: *least overhead*, *most cost-effective*, *no manual effort*, *temporary credentials*, *across the organization*…
5. **Opciones en orden (A → última)**: cada una con ✅ o ❌ y **por qué** es o no la adecuada.
6. **Lección**: una regla corta para recordar.

### Plantilla

```markdown
## Escenario
...
## Necesidad
...
## Elementos del problema
- ...
## Restricciones
- ...
## Análisis de opciones
- **A.** ... ✅/❌ — porque ...
- **B.** ... ✅/❌ — porque ...
## Lección
...
```

> 💡 **Practícalo con IA.** El [coach SCS-C03](skills/README.md) usa este método: te plantea casos originales, te pide los 6 pasos y cuestiona tu respuesta antes de darte el veredicto. Verifica siempre sus datos en la documentación oficial: la IA también se equivoca.

La [metodología completa](metodologia/README.md) explica el ciclo **Entender → Caso → Defensa → Verificar**, las 8 preguntas incómodas que debes hacerte en cada caso, el cuaderno de errores y laboratorios opcionales.

---

## 📅 Plan de estudio

### Prioridad según el peso y las novedades

1. **IAM (20 %)**: evaluación de políticas, cross-account, Identity Center, Access Analyzer, ABAC.
2. **Novedades C03**: GenAI/Bedrock Guardrails, OCSF/Security Lake, enmascarar datos, material importado vs generado, Private CA, root centralizado, RCP, declarative policies.
3. **Data Protection e Infra (18 % cada uno)**: KMS a fondo, WAF/Shield/CloudFront, SG vs NACL.

### Plan de 2 semanas (unas 3 horas al día)

Es un plan exigente, pensado para quien ya tiene experiencia con AWS (por ejemplo, otra certificación). Si estás empezando, estíralo a 4–6 semanas.

| Día | Foco | Actividad |
|---|---|---|
| 1 | Guía oficial | Leer el índice y [el-examen.md](referencia/el-examen.md) y marcar lo que no dominas |
| 2–3 | IAM | Evaluación de políticas, SCP/RCP, boundaries y session policies, Identity Center, Roles Anywhere, Verified Permissions, Access Analyzer · [P54–P73](preguntas/04-identity-and-access-management.md) |
| 4–5 | Data Protection | KMS (tipos, key policy, multirregión, importado, XKS), CloudHSM, Secrets Manager, Object Lock, Backup Vault Lock, Private CA, enmascarado · [P74–P89](preguntas/05-data-protection.md) |
| 6–7 | Infrastructure | WAF, Shield, CloudFront, Network Firewall, DNS Firewall, Verified Access, híbrido (DX, VPN, MACsec), Inspector, Session Manager, **Bedrock Guardrails** · [P35–P53](preguntas/03-infrastructure-security.md) |
| 8 | Detection | GuardDuty (todas sus protecciones), Security Hub, Security Lake, CloudTrail (org, data events, Lake), destinos de logs · [P1–P20](preguntas/01-detection.md) |
| 9 | Incident Response | Revocar sesiones, aislamiento, evidencia forense, automatización con EventBridge, FIS, Resilience Hub, ARC · [P21–P34](preguntas/02-incident-response.md) |
| 10 | Governance | Organizations (todas las políticas), Control Tower, Config, Firewall Manager, Service Catalog, Audit Manager, Artifact · [P90–P100](preguntas/06-security-foundations-and-governance.md) |
| 11 | Repaso | [Casos difíciles](casos-dificiles/README.md) + [referencia](referencia/) + sesión de "cambia la restricción" con el [coach](skills/README.md) |
| 12 | Simulacro 1 | El examen de práctica oficial de [AWS Skill Builder](https://skillbuilder.aws/). Anota los aciertos **por dominio** |
| 13 | Refuerzo | Repasar los 2 dominios más débiles en la documentación y repetir sus preguntas |
| 14 | Simulacro 2 | Repetir y confirmar el ritmo (~2,5 min por pregunta) |

### Consejos para el día del examen

- Lee **primero la última frase** (qué te piden) y luego busca las **restricciones**: *least overhead*, *most cost-effective*, *no manual effort*, *temporary credentials*, *across the organization*.
- Descarta primero las opciones **imposibles**, luego las que **no cumplen una restricción**, y elige entre las que quedan la **más nativa**.
- En respuesta múltiple, las correctas suelen ser **complementarias**, no redundantes.
- Marca las preguntas dudosas y vuelve al final: **nunca dejes nada en blanco**.

---

## 🤝 Cómo contribuir

- **¿Encontraste un error?** Abre un *issue* con el enlace a la documentación oficial que lo respalda.
- **¿Quieres sumar un escenario?** Abre un *pull request* usando la plantilla de arriba. Solo escenarios **originales**: no se aceptan preguntas del examen real ni de bancos de "dumps".
- **Términos:** explicación en español, nombres de servicios y términos del examen en inglés.

Si te sirvió, dale una ⭐ al repositorio y compártelo con quien esté preparando el examen.

---

## 👋 Autor

Aprobé el **AWS Certified Security – Specialty (SCS-C03)** y armé esta guía con lo que me sirvió para prepararlo. En TikTok cuento cómo lo preparé y comparto tips de AWS y seguridad en la nube.

- 🎵 TikTok: [@cloudgusto](https://www.tiktok.com/@cloudgusto)

¿Dudas o sugerencias? Abre un *issue* o escríbeme por TikTok.

---

<sub>Material no oficial, sin afiliación con Amazon Web Services. AWS y sus nombres de servicio son marcas de Amazon.com, Inc. o sus filiales. La estructura de dominios, tareas y habilidades proviene de la guía oficial del examen SCS-C03, resumida y explicada en español. Última revisión: diciembre de 2026.</sub>
