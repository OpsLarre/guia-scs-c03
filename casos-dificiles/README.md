# 🔥 Casos difíciles

Son los escenarios donde **la opción más tentadora es la incorrecta**, donde es fácil equivocarse en un primer análisis o donde la trampa es especialmente buena. Están dentro del [banco de preguntas](../preguntas/README.md) marcados con 🔥, y su respuesta incluye el análisis completo con el método de 6 pasos:

1. **Escenario**: qué está pasando.
2. **Necesidad**: qué hay que lograr.
3. **Elementos del problema**: lista breve.
4. **Restricciones**: lo que descarta opciones.
5. **Análisis de opciones**: cada opción en orden, con ✅ o ❌ y el porqué.
6. **Lección**: la regla que te llevas.

> Intenta resolverlos **antes** de leer la columna "Por qué es difícil": ahí está la pista.

| P | Caso | Dominio | Por qué es difícil | Lección |
|---|---|---|---|---|
| [P21](../preguntas/02-incident-response.md#p21---descargas-masivas-con-credenciales-robadas) | Descargas masivas con credenciales robadas | Incident Response | Tres opciones parecen razonables | Revocar → aislar → preservar → investigar → corregir |
| [P23](../preguntas/02-incident-response.md#p23---claves-de-acceso-subidas-a-un-repositorio-público-elige-2) | Claves de acceso en un repositorio público | Incident Response | El credential report sí mide el uso de la API | Contener = desactivar; detectar = credential report |
| [P26](../preguntas/02-incident-response.md#p26---la-sesión-ssh-que-sobrevive-al-aislamiento) | La sesión SSH que sobrevive al aislamiento | Incident Response | *Connection tracking* poco conocido | Rastreada = sobrevive; no rastreada = muere |
| [P28](../preguntas/02-incident-response.md#p28---ordering-un-botón-para-aislar-desde-security-hub) | Ordering: custom action de Security Hub | Incident Response | Hay que respetar dependencias | Crear → conectar → usar |
| [P29](../preguntas/02-incident-response.md#p29---la-clave-del-atacante-que-no-termina-de-morir) | La clave KMS que no termina de morir | IR / Data Protection | Hay que leer el ID de la clave | `mrk-` = eliminar las réplicas |
| [P30](../preguntas/02-incident-response.md#p30---permisos-distintos-para-incidentes-simultáneos) | Permisos para incidentes simultáneos | IAM / IR | Un rol vacío + session policy no funciona | Session policy por sesión; boundary por entidad |
| [P31](../preguntas/02-incident-response.md#p31---la-instancia-forense-que-arranca-y-se-apaga) | La instancia que arranca y se apaga | Data Protection / IR | Síntoma poco intuitivo | "Arranca y se termina" = permisos KMS |
| [P39](../preguntas/03-infrastructure-security.md#p39---que-el-alb-solo-acepte-tráfico-de-mi-cloudfront-elige-2) | Solo tráfico de mi CloudFront | Infrastructure | El "SG de CloudFront" no existe | Header secreto = mi distribución |
| [P54](../preguntas/04-identity-and-access-management.md#p54---la-lambda-que-no-puede-leer-sus-archivos) | La Lambda que no lee sus archivos | IAM | La respuesta es necesaria, pero no suficiente | `bucket` ≠ `bucket/*` |
| [P55](../preguntas/04-identity-and-access-management.md#p55---ordering-identity-center-con-un-idp-externo) | Ordering: Identity Center + IdP | IAM | Es fácil meter SCIM en el orden | Metadata primero, configuración después |
| [P61](../preguntas/04-identity-and-access-management.md#p61---entrar-a-una-cuenta-de-otra-organización-elige-2) | Rol en otra organización | IAM | SCP vs RCP | Trust policy + `sts:AssumeRole` |
| [P66](../preguntas/04-identity-and-access-management.md#p66---compartir-un-pool-de-ipam-solo-con-ciertas-personas) | IPAM + RAM solo para ciertas personas | IAM / Governance | La opción más estricta es la incorrecta | RAM comparte a la cuenta; IAM elige a las personas |
| [P67](../preguntas/04-identity-and-access-management.md#p67---kms-dice-que-no-aunque-iam-dice-que-sí-elige-2) | KMS dice que no aunque IAM dice que sí | Data Protection | Key policy y SCP por encima de IAM | SCP → key policy → IAM → grants |
| [P80](../preguntas/05-data-protection.md#p80---un-token-para-una-lambda-al-menor-costo) | Token para Lambda al menor costo | Data Protection | Secrets Manager parece lo obvio | Sin rotación + costo = Parameter Store |
| [P91](../preguntas/06-security-foundations-and-governance.md#p91---reglas-en-todas-las-cuentas-y-config-activo-en-las-nuevas-elige-2) | Conformance pack + StackSets | Governance | Dos opciones "funcionan" | ¿De qué servicio es admin delegado? |
| [P93](../preguntas/06-security-foundations-and-governance.md#p93---etiqueta-obligatoria-con-valores-aprobados) | Etiqueta obligatoria con valores aprobados | Governance | Las tag policies no exigen que la etiqueta exista | Valor = tag policy; presencia = SCP `Null` |
| [P96](../preguntas/06-security-foundations-and-governance.md#p96---nada-de-ssh-abierto-a-internet) | Nada de SSH abierto a internet | Governance | La SCP "preventiva" no se puede implementar | "SCP que lee puertos" = trampa |

## Lo que tienen en común

- **Lee el detalle técnico del enunciado:** un prefijo `mrk-`, "otra organización", "varias instancias en la subred". Casi siempre es la pista.
- **La opción más estricta o más completa no siempre gana.** Gana la que funciona **en el nivel correcto** (cuenta vs identidad, configuración vs tráfico, sesión vs entidad).
- **Descarta lo técnicamente imposible primero:** SCP que leen puertos, "SG de CloudFront", claves KMS que se copian, servicios que "invocan Lambda directamente".
- **Ante la duda, manda la documentación oficial.**

---

[⬅️ Volver al índice](../README.md)
