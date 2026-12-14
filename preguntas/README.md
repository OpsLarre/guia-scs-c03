# 📝 100 preguntas de práctica SCS-C03

Banco de **100 preguntas de práctica** para **AWS Certified Security – Specialty (SCS-C03)**, organizadas por dominio.

> ⚠️ **No son preguntas del examen real.** Son escenarios **originales**, escritos para practicar los conceptos de la guía oficial y revisados contra la documentación de AWS. Si alguna te recuerda a algo que viste en otro lado es porque los conceptos se repiten, no las preguntas. No compartas ni pidas preguntas reales: viola el acuerdo de certificación de AWS.

## Cómo usarlas

1. Lee el escenario y la pregunta.
2. Antes de abrir la respuesta, aplica el método: **escenario → necesidad → elementos → restricciones → opciones de la A a la última**.
3. Abre **"Ver respuesta"**: cada opción trae ✅ o ❌ y el porqué, y al final una **lección** corta.
4. Anota tu resultado en la [tabla de control](#-tabla-de-control).

🔥 = **caso difícil**: hay una trampa fuerte. Su respuesta incluye el análisis completo (necesidad, elementos, restricciones y argumentos que no se sostienen).

## 📂 Preguntas por dominio

La cantidad sigue, de forma aproximada, el peso de cada dominio en el examen.

| # | Dominio | Peso | Preguntas | Archivo |
|---|---|---|---|---|
| 1 | Detection | 16 % | P1 – P20 (20) | [01-detection.md](01-detection.md) |
| 2 | Incident Response | 14 % | P21 – P34 (14) | [02-incident-response.md](02-incident-response.md) |
| 3 | Infrastructure Security | 18 % | P35 – P53 (19) | [03-infrastructure-security.md](03-infrastructure-security.md) |
| 4 | Identity and Access Management | 20 % | P54 – P73 (20) | [04-identity-and-access-management.md](04-identity-and-access-management.md) |
| 5 | Data Protection | 18 % | P74 – P89 (16) | [05-data-protection.md](05-data-protection.md) |
| 6 | Security Foundations and Governance | 14 % | P90 – P100 (11) | [06-security-foundations-and-governance.md](06-security-foundations-and-governance.md) |

**Tipos de pregunta incluidos:** opción múltiple, respuesta múltiple ("elige 2" o "elige 3"), **ordering** (P28, P55) y **matching** (P90), igual que en el examen.

**Temas nuevos de C03 cubiertos:** Security Lake/OCSF (P12), validar hallazgos (P19), FIS y Resilience Hub (P33), Bedrock Guardrails (P52), Verified Access (P53), Roles Anywhere (P68), Verified Permissions (P69), enmascarar datos en logs (P82), material importado vs generado (P81, P83), claves multirregión (P29, P84), Private CA (P85), RCP (P98), declarative policies (P99) y root centralizado (P100).

## 🔥 Casos difíciles

| P | Caso | Archivo |
|---|---|---|
| P21 | Descargas masivas con credenciales robadas | [02-incident-response.md](02-incident-response.md) |
| P23 | Claves de acceso subidas a un repositorio público (elige 2) | [02-incident-response.md](02-incident-response.md) |
| P26 | La sesión SSH que sobrevive al aislamiento | [02-incident-response.md](02-incident-response.md) |
| P28 | Ordering: un botón para aislar desde Security Hub | [02-incident-response.md](02-incident-response.md) |
| P29 | La clave del atacante que no termina de morir | [02-incident-response.md](02-incident-response.md) |
| P30 | Permisos distintos para incidentes simultáneos | [02-incident-response.md](02-incident-response.md) |
| P31 | La instancia forense que arranca y se apaga | [02-incident-response.md](02-incident-response.md) |
| P39 | Que el ALB solo acepte tráfico de mi CloudFront (elige 2) | [03-infrastructure-security.md](03-infrastructure-security.md) |
| P54 | La Lambda que no puede leer sus archivos | [04-identity-and-access-management.md](04-identity-and-access-management.md) |
| P55 | Ordering: Identity Center con un IdP externo | [04-identity-and-access-management.md](04-identity-and-access-management.md) |
| P61 | Entrar a una cuenta de otra organización (elige 2) | [04-identity-and-access-management.md](04-identity-and-access-management.md) |
| P66 | Compartir un pool de IPAM solo con ciertas personas | [04-identity-and-access-management.md](04-identity-and-access-management.md) |
| P67 | KMS dice que no aunque IAM dice que sí (elige 2) | [04-identity-and-access-management.md](04-identity-and-access-management.md) |
| P80 | Un token para una Lambda al menor costo | [05-data-protection.md](05-data-protection.md) |
| P91 | Reglas en todas las cuentas y Config activo en las nuevas (elige 2) | [06-security-foundations-and-governance.md](06-security-foundations-and-governance.md) |
| P93 | Etiqueta obligatoria con valores aprobados | [06-security-foundations-and-governance.md](06-security-foundations-and-governance.md) |

## 📊 Tabla de control

Marca tus aciertos en cada intento. Si un dominio queda por debajo del 70 %, vuelve a su archivo en [dominios/](../dominios/) antes de repetir.

| Dominio | Preguntas | Intento 1 | Intento 2 | Intento 3 |
|---|---|---|---|---|
| 1 · Detection | P1–P20 (20) | __ / 20 | __ / 20 | __ / 20 |
| 2 · Incident Response | P21–P34 (14) | __ / 14 | __ / 14 | __ / 14 |
| 3 · Infrastructure Security | P35–P53 (19) | __ / 19 | __ / 19 | __ / 19 |
| 4 · IAM | P54–P73 (20) | __ / 20 | __ / 20 | __ / 20 |
| 5 · Data Protection | P74–P89 (16) | __ / 16 | __ / 16 | __ / 16 |
| 6 · Governance | P90–P100 (11) | __ / 11 | __ / 11 | __ / 11 |
| **Total** | **100** | __ / 100 | __ / 100 | __ / 100 |

## 🔑 Clave de respuestas rápida

<details><summary>Ver la clave completa</summary>

| P | R | P | R | P | R | P | R |
|---|---|---|---|---|---|---|---|
| 1 | C | 26 | D | 51 | B | 76 | C |
| 2 | A | 27 | A | 52 | D | 77 | B |
| 3 | B | 28 | orden | 53 | B | 78 | D |
| 4 | D | 29 | D | 54 | A | 79 | C |
| 5 | C | 30 | C | 55 | orden | 80 | A |
| 6 | A | 31 | B | 56 | C | 81 | B |
| 7 | C | 32 | A | 57 | D | 82 | C |
| 8 | A, D | 33 | B | 58 | B | 83 | C |
| 9 | B | 34 | B, D | 59 | A, C | 84 | B |
| 10 | A | 35 | B | 60 | A | 85 | D |
| 11 | D | 36 | A, C | 61 | A, C | 86 | D |
| 12 | B | 37 | C | 62 | B | 87 | A |
| 13 | C | 38 | D | 63 | A | 88 | D |
| 14 | B | 39 | A, C | 64 | B, D | 89 | A, C |
| 15 | A | 40 | A, B | 65 | B, D | 90 | matching |
| 16 | D | 41 | A, D | 66 | C | 91 | A, D |
| 17 | D | 42 | B | 67 | A, C | 92 | C |
| 18 | D | 43 | C | 68 | C | 93 | D |
| 19 | C | 44 | C | 69 | D | 94 | C |
| 20 | A, C, E | 45 | B, D | 70 | B | 95 | A |
| 21 | B | 46 | A, C | 71 | A | 96 | D |
| 22 | C | 47 | A, D | 72 | D | 97 | B |
| 23 | B, D | 48 | A, C | 73 | C | 98 | C |
| 24 | A | 49 | A | 74 | B | 99 | A |
| 25 | C | 50 | B | 75 | A | 100 | D |
</details>

---

[⬅️ Volver al índice principal](../README.md)
