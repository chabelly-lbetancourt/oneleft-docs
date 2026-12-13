# 70 · HU-034 Compartir mi plan con un contacto de confianza

**Fecha:** 12/12/2026 · **Sprint:** 22 (11/12–17/12/2026)

## 1. Planificación

| Issue | Tipo | MoSCoW | Puntos | Resultado |
|---|---|---|---|---|
| backend#51 · HU-034 Compartir mi plan con un contacto de confianza | Historia | Could | 3 | cerrada el 12/12/2026 (backend en la PR #156, fusionada el 25/11/2026) |
| frontend#189 · Enlace para un contacto de confianza en la web y la app | Historia | | | PR #190, cerrada |
| docs#61 · [Épica] EP-04 Unirse y asistir | Épica | | | cerrada el 12/12/2026 |

**Por qué:** es una función de seguridad personal. Quien va a quedar con desconocidos puede mandar a alguien de confianza con quién queda, dónde y cuándo, sin que esa persona tenga que crearse una cuenta. Era la última historia abierta de la épica EP-04.

## 2. Backend: el enlace secreto

Todo vive en `plans`, junto a los planes compartidos de HU-024 ([entrada 20](20-hu024-compartir-enlace.md)), y reutiliza sus piezas (la ruta pública `/api/v1/public/**`, la ruta `plans-shared` del gateway y `ShareProperties.webUrl`).

| Operación | Quién | Respuesta |
|---|---|---|
| `POST /api/v1/plans/{planId}/trusted-links` | Quien organiza o participa | `201` con la dirección del enlace, que solo se da esta vez |
| `GET /api/v1/plans/{planId}/trusted-links` | Con sesión | Solo mis enlaces vigentes, sin la dirección, como mucho 5 |
| `DELETE /api/v1/plans/{planId}/trusted-links/{linkId}` | Con sesión | `204`, idempotente |
| `GET /api/v1/public/plans/trusted-links/{token}` | Cualquiera con el enlace | El título, la actividad, el punto de encuentro exacto, el inicio y el fin, el estado, quién organiza, quién comparte y hasta cuándo vale |

Errores con su `code`: `403 plan.notParticipant`, `404 plan.notFound`, `409 trustedLink.planOver` (plan terminado o cancelado), `409 trustedLink.limit` (5 enlaces vigentes por persona y plan) y `404 trustedLink.notFound` en la lectura pública. Migración `V19__plan_trusted_links.sql`, solo con una tabla nueva.

### Modelo de amenazas (resumen)

Lo que se protege es dónde y cuándo va a estar una persona, y con quién. Quien ataca puede ser alguien que quiere encontrarla, alguien del propio plan que quiere saber a quién se lo han contado los demás o cualquiera que recorra la API.

| Amenaza | Control |
|---|---|
| Adivinar o enumerar enlaces | Secreto de 256 bits de `SecureRandom` (43 caracteres). **El mismo `404 trustedLink.notFound`** para un enlace que nunca existió, caducado, revocado, mal formado o de alguien que ya salió del plan (un test compara las respuestas enteras). Regla del gateway `trusted-links`: 30 lecturas por minuto y por IP |
| Fuga de la base de datos o de una copia | **Solo se guarda el SHA-256 del secreto** (`token_hash`). La dirección se da una vez, en el `201`, y nunca más: ni en la lista ni en la exportación de datos |
| Un enlace que dura más que su propósito | Caduca al terminar el plan (inicio + 3 h) y deja de valer en cuanto quien lo creó sale del plan. Se borra con el plan, con la cuenta (HU-045) y, una vez caducado, con una limpieza cada 10 minutos |
| Que otra persona cree o revoque mis enlaces | Solo se crean para una misma. Listar y revocar se limitan a enlace, plan y persona: revocar uno ajeno responde el mismo `204` y no lo toca |
| Exponer al resto del grupo | El contacto ve solo el nombre de quien organiza y de quien comparte: ni ids, ni participantes, ni descripción, ni chat. El id del plan no va en la respuesta |
| Fugas por cachés, `Referer` o buscadores | `Cache-Control: no-store`, `Referrer-Policy: no-referrer` y `X-Robots-Tag: noindex, nofollow`. **Sin vista previa:** a diferencia de HU-024, no hay página con Open Graph, porque un enlace privado no debe tener previsualización |
| Crear enlaces en masa | 5 vigentes por persona y plan, comprobados con el plan bloqueado, y el límite general de la API |

**Riesgos aceptados y documentados en la PR #156:** el secreto va en la ruta de la URL, así que aparece en los registros de acceso del proxy y del gateway; y quien lo recibe puede reenviarlo, aunque la persona puede revocarlo cuando quiera.

| Decisión | Motivo |
|---|---|
| **OneLeft no manda correos ni SMS:** la persona envía el enlace con la hoja de compartir | El backend nunca sabe quién es el contacto: no hay datos nuevos de terceros |
| **Se muestra el punto de encuentro exacto** (HU-024 lo redondea) | El propósito es que el contacto sepa dónde está la persona |
| **Revocar borra la fila** | Menos datos guardados; "revocado" es "no existe" |
| **Un plan cancelado conserva sus enlaces hasta su fin**, con el estado `CANCELLED` | Así el contacto se entera de que la quedada no se hace |
| **La lista de espera no puede compartir** | Todavía no va al plan |

## 3. Web y app: la sección "Contacto de confianza" y la página pública

- **`app-trusted-contact`**, en el detalle de un plan al que voy (como organizadora o participante) mientras no ha terminado ni se ha cancelado. Explica qué verá el contacto, que la dirección se enseña una sola vez y cuándo deja de valer. "Crear enlace y compartir" crea el enlace y lo entrega en el momento: la hoja nativa en la app Android, la Web Share API en el navegador o, si no hay ninguna, el portapapeles, avisándolo en una región `role="status"`. Debajo, la lista de mis enlaces vigentes con "Revocar" y una confirmación en línea. Con 5 enlaces el botón se desactiva y dice por qué.
- **`/trusted/:token`**, ruta pública fuera de los guards, con el diseño de las páginas de acceso: el plan, su estado en palabras (un plan cancelado se destaca), el punto de encuentro con un enlace a OpenStreetMap, quién organiza, quién comparte y hasta cuándo vale. Un `404` da **un único mensaje genérico**; cualquier otro fallo ofrece "Reintentar".
- **Privacidad del secreto en la web:** la página añade `noindex` y `no-referrer` mientras está abierta, el enlace al mapa lleva `rel="noopener noreferrer"` y no se carga nada de otro sitio. El secreto solo vive en la dirección y en memoria: nunca en `localStorage`, `sessionStorage` ni la consola (lo comprueban un test unitario y el E2E).
- **nginx:** `location ^~ /trusted/` con las mismas cabeceras y `access_log off`, para que el secreto no quede en el registro del servidor web. El *smoke test* de la imagen en la CI comprueba esas cabeceras.

> **Pendiente: capturas** de la sección "Contacto de confianza" (crear, la dirección recién creada, la lista con "Revocar") y de la página pública `/trusted/…`, también con un plan cancelado y con un enlace que ya no vale. No se generaron en este hito.

## 4. El fallo que encontró la revisión antes de fusionar

La PR #190 pasó por una revisión independiente antes de fusionarse, y encontró un fallo que los tests no cubrían: **la dirección del enlace recién creado, que solo se enseña una vez, desaparecía cada vez que el detalle del plan se refrescaba** (el detalle se vuelve a leer, por ejemplo, con los avisos en tiempo real).

**La causa:** el `effect` que reinicia la sección (vaciar la dirección, volver a leer los enlaces) dependía de la entrada `plan`, que es un objeto nuevo en cada refresco aunque el plan sea el mismo. Así, cualquier refresco borraba una dirección que el servicio ya no puede volver a dar.

**El arreglo** (segundo commit de la PR, `fix(plans): keep the trusted link address when the plan is refreshed #189`): un `computed` con solo el id del plan, del que depende el `effect`. Al ser el id el mismo, el `computed` no cambia y la sección no se reinicia; con otro plan, sí. Lo cubre el test `should keep the address just created when the same plan is refreshed`. Según la revisión, ese test falla sin el arreglo; no se ha vuelto a comprobar para esta entrada.

## 5. Pruebas

- **Backend (PR #156):** unitarias `TrustedLinkTokenTest`, `TrustedLinkServiceTest`, `RateLimitRulesTest` y `HexagonalArchitectureTest`, en local y en verde. Integración con Testcontainers en la CI: `TrustedLinkIntegrationTest` (401 sin token, el enlace es de solo lectura, 403/404/409, el límite de 5, el mismo `404` en los cinco casos, la limpieza de caducados, la exportación y el borrado de la cuenta); borra los planes que crea, y sus enlaces con ellos.
- **Web (PR #190):** 148 tests en 10 ficheros con HTTP simulado (cifra de la descripción de la PR, antes del commit del arreglo); lint, build y tipos del E2E en verde. E2E nuevo `e2e/trusted-link.e2e.ts`, que responde el plan y sus enlaces en el navegador (no crea datos). No se ejecutaron los E2E en local; la CI de la PR, con la etiqueta `e2e`, pasó en verde.

## 6. El cierre de la historia y de la épica EP-04

La historia backend#51 se cerró el 12/12/2026 con sus cuatro casillas marcadas. La de la hoja nativa lleva la nota "implementado y cubierto por tests; sin comprobar en un Android real", **y la comprobación queda en frontend#182** ([entrada 69](69-prueba-en-android-real-y-cierre-de-stories.md)), como se hizo con las historias de Stories. Con ella se cerró la épica EP-04 (docs#61).

## 7. Pendiente

- **La hoja nativa de compartir no se ha comprobado en un Android real** (frontend#182), ni la Web Share API en un navegador móvil real.
- **Sin revisar si Caddy escribe en su registro de acceso** las rutas `/trusted/…` y `/api/v1/public/plans/trusted-links/…` (pertenece a `oneleft-infra`). Las cabeceras de nginx solo se han comprobado en la imagen de la CI, no en `pre` ni en `pro`.
- Sin auditoría con axe, Lighthouse ni lector de pantalla: roles, nombres y foco solo los cubren los tests unitarios.
- Capturas (apartado 3).
