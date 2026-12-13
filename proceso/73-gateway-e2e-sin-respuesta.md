# 73 · Incidencia: el gateway del stack de E2E dejaba de responder tras unos 124 tests

**Fecha:** 12/12/2026 · **Sprint:** 22 (11/12–17/12/2026)

## 1. Planificación

| Issue | Tipo | MoSCoW | Puntos | Resultado |
|---|---|---|---|---|
| backend#162 · El gateway deja de responder tras unos 124 tests E2E | Bug | | | abierto, en `Backlog` |
| frontend#196 · Más hilos de petición para el gateway del stack de E2E | Tarea | | | PR #197, cerrada |

**Por qué:** el job de E2E de la PR de mis estadísticas y los avales (frontend#195, [entrada 72](72-hu043-hu061-estadisticas-y-avales.md)) fallaba en sus dos últimos tests sin que el cambio tuviera nada que ver con ellos. Con la batería creciendo en cada historia, el fallo iba a bloquear todas las PR siguientes.

## 2. El síntoma

En el proyecto `en` de Playwright, `e2e/user-menu.e2e.ts` se quedaba en "Loading your profile…" y `e2e/waitlist.e2e.ts` agotaba su tiempo. **Fallaron dos veces seguidas y en el mismo sitio**, siempre los dos últimos tests de la ejecución.

## 3. Cómo se diagnosticó

| Pista | Qué dijo |
|---|---|
| Los dos últimos tests fallan dos veces en el mismo sitio | No es un test inestable: algo se agota a partir de cierto número de tests |
| **En la traza de Playwright, ninguna petición al gateway recibe respuesta** (`/api/v1/users/me`, `/api/v1/plans/mine`, `/api/v1/users/me/profile`…), y **Keycloak sí** | El problema está en el gateway, no en la red ni en el inicio de sesión |
| **El límite de peticiones sigue activo**, pero subido a 1000 por persona y minuto en ese stack ([entrada 66](66-cancelar-un-plan.md)), y las peticiones no reciben ningún status | No es un `429` como el de la entrada 66. El limitador no queda descartado como causa del cuelgue: consulta Redis en cada petición, y una conexión atascada también dejaría el gateway sin responder |
| **Las ramas con 120 y 122 tests pasaban**; la de #195, con 126, fallaba | El fallo depende del número de tests, no de lo que hacen los nuevos |

**Hipótesis (sin confirmar con un volcado de hilos):** el gateway es Spring Cloud Gateway sobre servlets (WebMVC en Tomcat) y hace de relé de los flujos en tiempo real (el SSE `/api/v1/plans/events/stream` y el WebSocket del chat). Cada test abre la app con hasta dos flujos. Si el hilo que retransmite un flujo no se libera cuando el navegador se va, el *pool* de Tomcat (200 hilos por defecto) se acaba y el gateway deja de atender cualquier petición. Si es así, **en producción el gateway se colgaría igual** cuando suficientes personas abrieran y cerraran la app.

## 4. El apaño, solo en pruebas

frontend#196 (PR #197) da más hilos al gateway **solo en el stack de E2E**: `SERVER_TOMCAT_THREADS_MAX: '800'` en `e2e/compose.e2e.yaml`, con un comentario que explica el motivo y enlaza backend#162. No cambia nada del gateway ni de los entornos reales.

La rama de #195 se rehízo sobre la de #197, y **su job de E2E pasó en verde con 132 tests** (66 tests en dos proyectos, `es` y `en`, contados en el código fusionado). Las dos PR se fusionaron el 12/12/2026.

| Decisión | Motivo |
|---|---|
| **Un apaño en el stack de pruebas** en vez de repartir o recortar tests | La batería puede seguir creciendo mientras se investiga, y el apaño se retira cuando el gateway esté arreglado |
| **El bug real se abrió aparte** (backend#162), con la hipótesis escrita como tal | Subir los hilos esconde el síntoma; si la hipótesis es cierta, solo retrasa el cuelgue |

## 5. Pendiente

- **El arreglo real del gateway** (backend#162): confirmar la causa con un volcado de hilos o métricas mientras está colgado (o descartar la hipótesis), que un flujo cuyo cliente se ha ido libere su hilo y su conexión, y un test que abra y cierre más flujos que hilos tiene el *pool*.
- Cuando esté arreglado, **quitar `SERVER_TOMCAT_THREADS_MAX`** de `e2e/compose.e2e.yaml`.
- **No verificado:** si `pre` o producción ya sufren el cuelgue. No se ha medido.
- Capturas: la traza de Playwright con las peticiones sin respuesta no se guardó en el repositorio. **Pendiente: captura** de la traza, si se vuelve a reproducir.
