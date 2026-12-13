# 71 · HU-031 Compatibilidad por nivel y aficiones

**Fecha:** 12/12/2026 · **Sprint:** 22 (11/12–17/12/2026)

## 1. Planificación

| Issue | Tipo | MoSCoW | Puntos | Resultado |
|---|---|---|---|---|
| backend#49 · HU-031 Compatibilidad por nivel y aficiones | Historia | Could | 5 | cerrada el 12/12/2026 (backend en la PR #157, fusionada el 25/11/2026) |
| frontend#192 · Compatibilidad en la lista y en el plan | Historia | | | PR #194, cerrada |
| backend#163 · La compatibilidad en el ranking de avisos (HU-031 + HU-012) | Tarea | | | abierta, en `Backlog` |
| docs#60 · [Épica] EP-03 Descubrir planes cercanos | Épica | | | cerrada el 12/12/2026 |

**Por qué:** ayudar a elegir a qué plan apuntarse con un número que se pueda explicar ("80 % compatible: una de tus aficiones, mismo nivel"). Era la última historia abierta de la épica EP-03.

## 2. Backend: reglas, no un modelo

La compatibilidad es una función pura del dominio de `plans` (`Compatibility`): reglas fijas, así que el mismo plan y el mismo perfil dan siempre el mismo resultado y cada punto se puede explicar. **No guarda nada:** usa la actividad y el nivel del plan y las aficiones del perfil con su nivel, que `users` ya daba a `plans` para el público del plan de HU-070 ([entrada 57](57-hu070-fecha-de-nacimiento-y-publico.md)). Sin migración y sin nada que exportar ni borrar.

La puntuación (0–100) es la suma de dos partes, y la respuesta trae siempre dos motivos, uno por parte:

| Parte | Puntos | Motivo |
|---|---|---|
| Actividad | 60 | `SAME_ACTIVITY`: es una de mis aficiones |
| | 30 | `SIMILAR_ACTIVITY`: tengo una afición de la misma categoría |
| | 0 | `NEW_ACTIVITY`: nada parecido en mi perfil (siempre para `OTHER`) |
| Nivel, en una afición mía | 40 | `SAME_LEVEL` o `ANY_LEVEL` (el plan no pide nivel) |
| | 20 | `CLOSE_LEVEL`: un nivel por encima o por debajo |
| | 0 | `LEVEL_GAP`: dos niveles de diferencia |
| Nivel, en una actividad que no está en mi perfil (cuento como principiante) | 40 | `ANY_LEVEL` o `BEGINNER_FRIENDLY` |
| | 20 o 0 | `NEEDS_EXPERIENCE`: el plan es intermedio (20) o avanzado (0) |

**Contrato:** el detalle y cada plan de `GET /api/v1/plans/nearby` traen `compatibility: {score, reasons}`, que es `null` en mis propios planes o si no se conoce mi perfil (sin fecha de nacimiento y género, o `users` caído). Una compatibilidad nunca hace fallar una petición. `GET /api/v1/plans/nearby?sort=COMPATIBILITY|DISTANCE` (por defecto, distancia) ordena los mismos 50 planes más cercanos de mayor a menor compatibilidad y, a igualdad, por cercanía.

| Decisión | Motivo |
|---|---|
| **Reglas en vez de un modelo**, con los pesos como constantes en una clase | Explicables y deterministas, que es lo que pide la historia |
| **Sin "afición favorita":** el motivo es `SAME_ACTIVITY` | El perfil no ordena las aficiones |
| **No se usa el historial de planes** | Los criterios hablan de actividad, nivel y aficiones, y añadiría una consulta por petición |
| **El orden se hace en memoria sobre los 50 más cercanos** | La búsqueda sigue siendo una sola consulta de PostGIS |
| **HU-012 no se toca** | Su ranking es el modelo `ranker` de `notifications`, que no conoce las aficiones: alimentarlo es un cambio propio |

## 3. Web y app

- La lista de planes cercanos y el detalle muestran la compatibilidad **como texto** ("80 % compatible"), nunca solo con color, con sus dos motivos traducidos (es/en). Componente nuevo `app-plan-compatibility`. Un motivo desconocido se omite; con `compatibility` nula no se muestra nada.
- Control accesible "Ordenar por: Distancia | Compatibilidad" en los filtros de la lista, que solo aparece si algún plan trae compatibilidad. `sort=COMPATIBILITY` solo se envía en ese caso, así que un backend sin el parámetro responde como antes. Cambiar el orden no vuelve a abrir el flujo en tiempo real.

> **Pendiente: capturas** de la compatibilidad en la lista y en el detalle, y del control de orden. No se generaron en este hito.

## 4. Pruebas

- **Backend (PR #157):** unitarias en local y en verde: `CompatibilityTest` (la tabla entera, casos límite y que toda combinación queda en 0–100 con dos motivos), `PlanServiceTest` y `AudienceServiceTest`. Integración con Testcontainers en la CI: `CompatibilityControllerTest` (puntuaciones, los dos órdenes, empates, filtros, el detalle para quien mira y para quien organiza, sin perfil, `401` y `400` con un `sort` desconocido); borra los planes que publica.
- **Web (PR #194):** tests unitarios del modelo, el componente, la lista, el *ticket* y el detalle, y un E2E nuevo, `e2e/compatibility.e2e.ts`, que responde la API en el navegador y no crea datos. La CI de la PR, con la etiqueta `e2e`, pasó en verde. Según la propia PR, los unitarios se pasaron en local **con el código de esta rama mezclado con otro trabajo en curso** (ver la lección de proceso de la [entrada 72](72-hu043-hu061-estadisticas-y-avales.md)); la rama sola solo la comprobó la CI.

## 5. El cierre de la historia y de la épica EP-03

backend#49 se cerró el 12/12/2026 con sus cuatro criterios marcados. El quinto criterio, "Base del ranking de notificaciones con IA (HU-012)", **salió de la historia y pasó a backend#163**: la compatibilidad ya existe en `plans`, pero el servicio `ranker` todavía no conoce las aficiones. Esa tarea pide usarla como una entrada más del ranking con un peso configurable, conservar la línea base por distancia de HU-012 ([entrada 53](53-hu012-avisar-a-quien-mas-probabilidad-tiene.md)) y repetir la evaluación con y sin ella. Con el cierre de la historia se cerró la épica EP-03 (docs#60).

## 6. Pendiente

- **backend#163**, en `Backlog`.
- **No verificado:** nada se ha visto en un navegador ni en un dispositivo, ni se ha probado contra un backend real con `sort=COMPATIBILITY`; sin auditoría con axe ni lector de pantalla (PR #194).
- **Decisiones por confirmar:** que quien no tiene fecha de nacimiento y género no vea compatibilidad (tampoco puede unirse a planes), y que el detalle de un plan haga ahora una llamada a `users` para quien no lo organiza (falla en silencio).
- Capturas (apartado 3).
