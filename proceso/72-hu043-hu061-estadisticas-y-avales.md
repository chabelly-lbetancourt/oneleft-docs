# 72 · HU-043 Mis estadísticas y HU-061 Avales de nivel

**Fecha:** 12/12/2026 · **Sprint:** 22 (11/12–17/12/2026)

## 1. Planificación

| Issue | Tipo | MoSCoW | Puntos | Resultado |
|---|---|---|---|---|
| backend#59 · HU-043 Mis estadísticas | Historia | Could | 3 | cerrada el 12/12/2026 (backend en la PR #158, fusionada el 25/11/2026) |
| backend#77 · HU-061 Avales de nivel por actividad | Historia | Could | 3 | cerrada el 12/12/2026 (backend en la PR #159, fusionada el 25/11/2026) |
| frontend#191 · Mis estadísticas en el perfil | Historia | | | PR #195, cerrada |
| frontend#193 · Avales de nivel en el perfil | Historia | | | PR #195, cerrada |
| docs#64 · [Épica] EP-07 Reputación y confianza | Épica | | | cerrada el 12/12/2026 |

**Por qué:** eran las dos últimas historias abiertas de la épica EP-07. La parte web de las dos va **en una sola PR (#195)** porque tocan los mismos ficheros del perfil y de la API de reputación; en el backend, la rama de HU-061 partió de la de HU-043 por la misma razón.

## 2. HU-043 Mis estadísticas

**Backend:** `GET /api/v1/reputation/me/stats?months=6&activities=5`, en `reputation`. **Sin tabla ni proyección nuevas:** todo se calcula al pedirlo sobre `track_record`, el historial que el servicio ya llena con `plan.attendance-closed` para las insignias (HU-044, [entrada 39](39-hu044-insignias.md)). Los totales usan la misma consulta que el perfil social de HU-048 ([entrada 41](41-hu048-perfil-social.md)), así que los números coinciden. Devuelve los planes de este mes, los completados, organizados frente a unidos, la actividad favorita, las actividades más hechas y una serie por meses (también los meses sin planes, con los meses de España). Errores: `400 stats.invalid` y `401`.

| Decisión | Motivo |
|---|---|
| **Calculado al leer**, sin proyección | Los datos ya estaban en `track_record`, con índice por persona |
| **"Organizado" sigue la regla de HU-048** (organizado y celebrado) | El perfil y mis estadísticas nunca enseñan dos números distintos |
| **La fecha de un plan es la del cierre de su asistencia** | Es la única que guarda el servicio |
| **Series con límite** (12 meses, 20 actividades) en vez de páginas | Caben en una respuesta |

**Web:** sección nueva "Mis estadísticas" en `/profile`, solo para mí (componente `app-my-stats`): "Este mes, 6 planes", completados, actividad favorita, organizados frente a unidos (texto y barra) y las actividades más hechas. La serie por meses es un gráfico de barras en HTML y CSS, sin librerías, con la cifra en cada barra, rayado además de color y una tabla para lectores de pantalla. Estados de carga, vacío y error con "Reintentar"; con `404`, `401` o `403` la sección se oculta y el resto del perfil funciona.

## 3. HU-061 Avales de nivel

Quien ha jugado con alguien avala el nivel que esa persona declara en una actividad: "Intermedio en pádel (avalado por 7)".

**Backend:** `POST` y `GET /api/v1/reputation/people/{userId}/endorsements`, migración `V5__endorsements.sql` con una tabla nueva y el motivo nuevo `ENDORSEMENT` en el libro de reputación.

### Reglas anti-abuso

Un aval es una afirmación sobre **otra persona**, así que sigue las reglas de los kudos (HU-060, [entrada 44](44-hu060-kudos.md)) y los límites anti-trampas (HU-066, [entrada 59](59-hu066-anti-trampas-de-reputacion.md)):

| Regla | Cómo |
|---|---|
| **Solo tras jugar juntos** | Las dos personas hicieron check-in en el mismo plan de esa actividad, comprobado con `track_record`, sin llamar a `plans`. Estar en el plan sin llegar no vale (`403 endorsement.notPlayedTogether`) |
| **Uno por persona, receptor y actividad** | Clave primaria (`409 endorsement.alreadyGiven`) |
| **Nadie se avala a sí mismo** | Regla y `CHECK` en la tabla (`400 endorsement.self`) |
| **+8 puntos a quien lo recibe**, por el mismo camino que los kudos | |
| **La misma persona en 30 días** | Cada aval vale la mitad que el anterior: 8, 4, 2, 1, 0 (`SAME_PERSON`) |
| **Parejas que se avalan entre sí** 2 o más veces en cada sentido en 30 días | No suman nada (`MUTUAL_PAIR`); uno en cada sentido son dos amigos, no una trampa |
| **Como mucho 5 avales al día** que den puntos a la misma persona | `DAILY_CAP` |
| **Solo cuenta el nivel avalado** | Si alguien cambia su nivel declarado, los avales del anterior no pasan al nuevo: nadie los junta como principiante para enseñarlos como avanzado |
| **Nunca se dice quién avaló** | La respuesta trae recuentos por actividad y nivel, los que yo he dado y dónde puedo avalar aún |

El aval se guarda y se cuenta aunque no dé puntos, como los kudos: lo que recortan las reglas es la reputación. Con el borrado de la cuenta (HU-045) se borran los avales recibidos y los dados pierden su autor.

**Web:** `app-person-hobbies` en `/people/:id` enseña "Pádel · Intermedio (avalado por 7)" con el recuento del nivel declarado, y nada si no hay avales. En el perfil de otra persona, las actividades que puedo avalar ofrecen "Avalar su nivel", con una confirmación que dice que es definitivo y anónimo, el resultado en una región `aria-live` y los errores traducidos. Mi perfil muestra "Avalado por N" bajo cada afición, y "Mi reputación" explica la entrada `ENDORSEMENT` (+8).

> **Pendiente: capturas** de "Mis estadísticas" (con datos y vacía), de los avales en el perfil de otra persona con su confirmación y de "Avalado por N" en mi perfil. No se generaron en este hito.

## 4. Lección de proceso: tres historias mezcladas en la misma copia

Un flujo con varios agentes implementó a la vez la parte web de tres historias (HU-031, [entrada 71](71-hu031-compatibilidad.md), HU-043 y HU-061) **en la misma copia local y sin commitear**, así que sus cambios quedaron mezclados en el árbol de trabajo, algunos en los mismos ficheros (las traducciones `es.json` y `en.json`, el perfil, la API de reputación).

Hubo que separarlas a mano, **por ficheros y, dentro de las traducciones, por claves**, en dos ramas: una para HU-031 (PR #194) y otra para HU-043 y HU-061 juntas (PR #195), que comparten ficheros. Por eso las dos PR dicen que los tests unitarios se pasaron en local "con otro trabajo en curso presente", y que la rama sola solo la ha comprobado la CI.

**Desde entonces, los agentes implementan en local y el commit y la PR se hacen aparte**, una historia cada vez, después de revisar lo que hay en el árbol de trabajo.

## 5. Pruebas

- **Backend (PR #158 y #159):** unitarias en local y en verde (`StatsRulesTest`, `StatsServiceTest`, `EndorsementRulesTest`, `EndorsementServiceTest` y una más en `AntiCheatRulesTest`, entre otras). Integración con Testcontainers en la CI: `MyStatsIntegrationTest` (fechas relativas a hoy, cada persona solo ve las suyas, `401`, `400 stats.invalid`), `EndorsementIntegrationTest` (`201` y +8 una vez, `409`, `400`, `403` sin plan juntos o sin check-in, `401`, que un tercero ve los recuentos pero no quién, la mitad y la pareja mutua) y `PersonalDataIntegrationTest`. Cada una borra lo que crea.
- **Web (PR #195):** tests unitarios de los componentes nuevos, el perfil, la página de la persona y la API de reputación, y dos E2E nuevos, `e2e/my-stats.e2e.ts` y `e2e/endorsements.e2e.ts`, que responden la API en el navegador y no crean datos. La CI de la PR pasó en verde, con 132 E2E, después de levantar el límite de hilos del gateway del stack de pruebas ([entrada 73](73-gateway-e2e-sin-respuesta.md)).

## 6. El cierre de las historias y de la épica EP-07

backend#59 y backend#77 se cerraron el 12/12/2026 con todos sus criterios marcados, y con ellas la épica EP-07 (docs#64).

## 7. Pendiente

- **No verificado (PR #195):** nada visto en un navegador ni en un dispositivo, ni contra un backend real; sin auditoría con axe ni lector de pantalla; el contraste de las barras rayadas no se ha medido.
- **Decisiones por confirmar** (PR #158 y #159):
  - un aval es para siempre: no se retira ni se cambia, así que quien ya avaló un nivel no puede avalar el nuevo si la persona cambia de nivel;
  - sin ventana de tiempo para avalar, al contrario que los 7 días de los kudos;
  - los números de los límites (5 al día, pareja a partir de 2 en cada sentido, 30 días);
  - no se comprueban los bloqueos (HU-033), igual que en los kudos;
  - sin aviso en tiempo real al recibir un aval.
- **Rollback de HU-061 delicado:** según la PR #159, la versión anterior del servicio no sabe leer el motivo `ENDORSEMENT` en el libro, así que revertirla con avales ya dados exige tratar esas entradas.
- Capturas (apartado 3).
