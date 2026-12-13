# 74 · HU-046 y HU-041 en el backend, las fotos del álbum en el resumen y el WebView antiguo

**Fecha:** 12/12/2026 · **Sprint:** 22 (11/12–17/12/2026)

## 1. Planificación

| Issue | Tipo | MoSCoW | Puntos | Resultado |
|---|---|---|---|---|
| backend#62 · HU-046 Planes con accesibilidad | Historia | Could | 2 | backend en la PR #160, fusionada; abierta, en `In Progress` (falta la web) |
| backend#58 · HU-041 Material y gastos del plan | Historia | Could | 3 | backend en la PR #161, fusionada; abierta, en `In Progress` (falta la web) |
| frontend#185 · Fotos del álbum en la tarjeta-resumen (HU-057) | Tarea | | | PR #188, cerrada |
| frontend#183 · La app se ve rota y la tarjeta falla en un WebView antiguo | Bug | | | PR #184, fusionada el 25/11/2026; abierto, en `In Progress` |

**Por qué:** las dos historias de backend son las siguientes de la lista y su parte web va después. La tarjeta-resumen y el WebView son lo que quedó pendiente de la prueba en el Android real ([entrada 69](69-prueba-en-android-real-y-cierre-de-stories.md)).

## 2. HU-046 Planes con accesibilidad (backend)

Quien organiza un plan puede decir qué hace accesible el lugar, y quien busca planes cercanos puede pedir solo los que lo tienen. **Es información del lugar, declarada por quien organiza:** OneLeft no la verifica, y no se guarda nada sobre la salud ni las necesidades de nadie (el filtro viaja en la petición y no se registra).

- **Lista cerrada** `AccessibilityFeature`: `WHEELCHAIR_ACCESSIBLE`, `STEP_FREE_ACCESS`, `ACCESSIBLE_TOILET` y `ACCESSIBLE_PARKING`, validada en el servidor (`400 plan.accessibility` con cualquier otro valor).
- **`meetingPoint.accessibility`** al publicar y en toda respuesta con punto de encuentro: el detalle, la búsqueda de cercanos (de donde la toma el mapa), mis planes, la vista pública de HU-024 y la del contacto de confianza de HU-034 ([entrada 70](70-hu034-contacto-de-confianza.md)). Vacía no significa "no accesible", sino "nada declarado".
- **`GET /api/v1/plans/nearby?accessibility=…`** (repetible): solo los planes que tienen **todas** las características pedidas; también en el flujo en tiempo real, con el campo nuevo en el evento `plan.published`.
- Migración `V20__plan_accessibility.sql` con una tabla nueva; compatible hacia atrás. No son datos personales: no entra en la exportación de HU-045.

Decisiones: las características viven en el punto de encuentro y no en el plan (la historia habla del lugar, y así cada vista que ya enseña el lugar las enseña); cuatro valores en vez de solo la silla de ruedas; filtro "todas", que es lo que espera quien las necesita.

## 3. HU-041 Material y gastos del plan (backend)

Quien organiza dice qué material hace falta y cuánto costará a cada persona, y el grupo dice quién lleva qué. **Es solo información:** OneLeft no mueve dinero ni registra deudas.

- **`costPerPerson`**: entero en céntimos (de 0 a 100000) y moneda explícita, por ahora solo `EUR`; `null` mientras no se diga nada.
- **`material`**: lista de hasta 20 cosas, cada una con si alguien la lleva y, **solo para el grupo del plan**, quién.
- Endpoints granulares para el coste y la lista (solo quien organiza) y "Lo llevo yo" / "Ya no lo llevo" (el grupo). Todo se puede cambiar hasta que el plan empieza; quien sale del plan deja de llevar lo que había dicho.
- Errores con su `code` (`plan.cost.amount`, `plan.cost.currency`, `plan.material.name`, `plan.material.limit`, `plan.material.taken`…), bloqueo optimista con reintento (`plan.busy`) y migración `V21__plan_needs.sql`, compatible hacia atrás. La exportación de HU-045 incluye lo pedido y lo que dije que llevaba, y el borrado de la cuenta lo limpia.

Decisiones: las necesidades viven dentro del agregado `Plan` (llegan en cada respuesta que ya trae el plan y comparten su bloqueo optimista: si dos personas piden la misma cosa a la vez, solo una la consigue); el dinero en céntimos con código ISO 4217; ni en la vista pública ni en la del contacto de confianza.

Las dos PR se fusionaron el 12/12/2026, primero la #160 y después la #161, que partía de ella (tocan los mismos ficheros y la #161 necesitaba el número de migración siguiente).

## 4. Las fotos del álbum en la tarjeta-resumen (frontend#185)

Segundo punto de frontend#182: la tarjeta-resumen de un plan terminado (HU-057, [entrada 64](64-hu057-hu058-resumen-y-sticker-para-stories.md)) lleva ahora las fotos más recientes del álbum (HU-052, [entrada 68](68-hu052-recuerdos-del-plan-cierre.md)).

| Decisión | Motivo |
|---|---|
| **Hasta 3 fotos en una fila**, cuadrados de 240 px recortados del centro con las esquinas redondeadas; con fotos, la figura de personas se reduce | Cuatro serían demasiado pequeñas y un mosaico de 2 × 2 no deja sitio a la figura |
| **Sin fotos, la tarjeta se dibuja exactamente como antes** | Sin álbum, con un error, sin respuesta en 8 s o con las imágenes `:pre` que aún no tienen el endpoint |
| **El lienzo nunca queda "contaminado":** las fotos se descargan con una petición CORS y se dibujan desde los datos decodificados, nunca desde un `<img>` de otro origen | Si no, la tarjeta no se podría exportar. Si el almacenamiento no manda cabeceras CORS para `GET`, esa foto se queda fuera |
| **Ningún token viaja al almacenamiento** | El enlace ya va firmado |
| **Solo fotos que la persona ya puede ver**, con la misma llamada autenticada del álbum | |
| **El texto de ayuda avisa de que el resumen lleva las últimas fotos del álbum** | El resumen se puede publicar y el álbum es del grupo |

**Incidencia en la CI:** la primera ejecución falló solo en el E2E nuevo, porque Playwright añade por su cuenta las cabeceras CORS a las respuestas que simula, así que "un almacenamiento sin CORS" no se podía simular quitándolas. El segundo commit hace fallar la petición, que es lo que ve la página en ese caso.

**Pruebas:** 43 tests en 5 ficheros con HTTP simulado; lint, build y tipos del E2E en verde; E2E en `e2e/story.e2e.ts` que responde el plan, el álbum y el almacenamiento en el navegador (no crea nada). Los E2E no se pudieron pasar en local (el inicio de sesión del stack local no respondía a tiempo); pasaron en la CI de la PR.

> **Pendiente: capturas** de la tarjeta-resumen con fotos y sin ellas. No se generaron en este hito.

## 5. El WebView antiguo (frontend#183)

El bug de la [entrada 69](69-prueba-en-android-real-y-cierre-de-stories.md) se arregló en la PR #184, fusionada el 25/11/2026 (la PR #188 parte de ella, porque usa `traceRoundedRect`):

- **La tarjeta ya no usa `roundRect`** (Chrome/WebView 99 o posterior): `traceRoundedRect` dibuja el rectángulo redondeado con `arcTo`, que tienen todos los WebView, siempre y sin detectar nada.
- **WebView mínimo 119** (`android.minWebViewVersion` en `capacitor.config.ts`): es el Chrome más antiguo para el que compila Angular 22 (la CSS de la app necesita al menos el 111).
- **Por debajo, una página pide actualizarlo** (`server.errorPath: 'webview-update.html'`): página estática en español e inglés, sin JavaScript, con un enlace a Android System WebView en Play Store. Sin ella, Capacitor 8 solo lo escribiría en Logcat y cargaría la app igualmente.

El bug sigue abierto, **a falta de verlo en un dispositivo**: el criterio "por debajo, la app pide actualizar el WebView" está implementado, pero no se ha visto en un móvil con un WebView antiguo. Cómo usa Capacitor esos dos ajustes se dedujo leyendo el código de `@capacitor/android` 8.5.

> **Pendiente: captura** de la página de actualización en un móvil con WebView antiguo y de la tarjeta en uno al día.

## 6. Pendiente

- **La parte web de HU-046 y HU-041:** elegir las características y el material al publicar, enseñarlos en el detalle, el mapa y la tarjeta del plan, el filtro de accesibilidad y el control "Lo llevo yo".
- **frontend#183:** instalar el APK de la CI en el Galaxy A20e (WebView 94) para ver la página de actualización y, con el WebView al día, crear la tarjeta. Tampoco se ha comprobado que el enlace abra Play Store.
- **Sin verificar si el almacenamiento de `pre` y `pro` permite CORS para `GET`** desde la web y desde la app (`https://localhost`). Si solo permite `PUT`, el resumen saldrá sin fotos allí hasta que se añada.
- **Por confirmar:** si hay que preguntar antes de incluir en el resumen fotos de otras personas del grupo.
- Lo que queda de frontend#182: la hoja nativa de compartir en un Android real, la duración y el barrio, y abrir la app desde el enlace del sticker.
- Capturas (apartados 4 y 5).
