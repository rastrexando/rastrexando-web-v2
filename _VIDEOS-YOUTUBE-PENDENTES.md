---
permalink: false
eleventyExcludeFromCollections: true
---

# Seguimiento de vídeos de YouTube

Última actualización: **2026-12-06**.

> Registro de investigación incremental. No eliminar candidatos sin una asociación clara: los casos dudosos quedan para consultar con Carlos.

## Actualización — 2026-12-06

- Punto de partida confirmado: **2026-11-02**, vídeo de Moscoso `7NZTHPEFxFg`, que sigue siendo el más reciente del catálogo.
- Revisadas primeras tandas visibles de YouTube para `rastrexo after:2026-11-02`, `andaina terror after:2026-11-02`, `"rastrexo" 2026`, `Ghalowin Moscoso`, `Cultural Verducido after:2026-11-02`, `"andaina nocturna" after:2026-11-02`, `"Camiño do Terror" 2026`, `VIGOrienta Samain 2026` y `Coruxo terror 2026`.
- Resultado: **ningún vídeo nuevo disponible y vinculable inequívocamente a nuestras fichas** en las búsquedas revisadas. No se añadieron vídeos al catálogo. Búsqueda parcial, no exhaustiva.
- Candidato no verificable conservado: **Rastrexo Ghalowin Moscoso 2026**, https://www.youtube.com/watch?v=q0g0i4rgUZs. El buscador lo indexa, pero YouTube devuelve «This video isn't available any more» y estado `ERROR` / `This video is unavailable`. No se pudieron verificar canal ni fecha de publicación; no incorporarlo mientras no esté disponible. No se afirma que fuese publicado después del 2 de noviembre.
- Descartado tras verificar descripción: **SAMAIN VIVO 2026 | TRAILER OFICIAL**, `HJ0urS6h1Vc`, canal Naim Codeseda Tielas, publicado el **2026-12-01**. Es una creación escénica colectiva de danza, interpretación y música, no un rastrexo ni una andaina del catálogo.
- El buscador web devolvió un resultado útil y después límites temporales; se continuó directamente con YouTube.

## Actualización — 2026-11-20

- Búsqueda de novedades desde el último vídeo del catálogo: **2026-08-29**, Los Pitufos de Verducido (`NAFo107VFoQ`).
- Añadido **GHALOWIN RASTREXO MOSCOSO 2026** (`7NZTHPEFxFg`), canal **Miscelanea Audiovisual**, publicado el **2026-11-02**: https://www.youtube.com/watch?v=7NZTHPEFxFg.
- Creada la ficha `calendarios/2026/rastrexo-do-ghalowin-moscoso.njk`, para el **2026-10-31**, con fuente original https://www.instagram.com/p/DeCpJsdsZLX/ (seleccionada por Carlos) y cartel local. Fecha, horario y precio también contrastados con otra publicación de SCR Moscoso: https://www.instagram.com/p/DeUOe8WMWwS/. Se priorizan fuentes originales frente a páginas que publicitan eventos. El enlace de Facebook `286380972085277` corresponde a 2018 y no se utilizó para asociar el vídeo.
- Ubicación aproximada: parroquia de Moscoso (también denominada Moscoxo), Pazos de Borbén. Validado el candidato administrativo de Nominatim para `Moscoxo, Pazos de Borbén`; las búsquedas por Moscoso devolvían homónimos ajenos al municipio.
- Inicialmente no se asignó organización por falta de atribución explícita. Tras la indicación de Carlos de usar la página de la organización, se vinculó `scr-moscoso`, **Sociedade Cultural e Recreativa de Moscoso**, con https://www.instagram.com/scr_moscoso/. La identidad del perfil se comprobó en su biografía. No se ha comparado su frecuencia de uso con Facebook. El anuncio específico se mantiene como `source_url`.
- No se detectaron códigos QR en el cartel mediante Vision de macOS.
- Revisadas primeras tandas de búsquedas generales de rastrexos y andainas de terror, y consultas nominales de O Camiño do Terror, VIGOrienta, Camos y Pexegueiro. No se encontraron otros vídeos posteriores al punto de partida vinculables inequívocamente con fichas existentes. Búsqueda parcial, no exhaustiva.
- Validación: `npm run build` completado; verificados ficha, cartel, mapa, calendario anual, vídeo único y primera posición del catálogo. `npm test` falla por la portada no generada cuando no hay eventos futuros y por una comprobación de orden en la ficha de la Triloxía de Samaín; no se modificaron esos archivos ni las pruebas pendientes del usuario.
- Los recuentos del resumen siguiente son históricos del lote 7; los candidatos anteriores se conservan sin cambios.

## Resumen

- Vídeos que ya estaban publicados al iniciar el registro: **10**.
- Vídeos vinculados en el lote 1: **14**.
- Vídeos vinculados en el lote 2: **23**.
- Vídeos vinculados en el lote 3: **10**.
- Vídeos vinculados en el lote 4: **24**.
- Vídeos vinculados en el lote 5: **27**.
- Vídeos vinculados en el lote 6: **11**.
- Vídeos vinculados en el lote 7: **12**.
- Candidatos pendientes de identificar o decidir: **22 grupos / 32 vídeos**.
- Vídeos independientes publicados: **4**.
- Total publicado tras el lote 7: **128 vídeos**, sin IDs duplicados.
- Corrección de recuento: al iniciar el lote 7 había **115 vídeos efectivos**, no 122; el inventario completo de frontmatter e independientes confirmó que el resumen anterior estaba desfasado en 7, sin que faltasen IDs por duplicidad.
- Clave de deduplicación: **ID de YouTube**.

## Progreso de búsquedas

| Consulta | Revisada | Alcance | Estado | Observaciones |
|---|---:|---|---|---|
| `Rastrexo` | 2026-09-27 | Primeros 100 resultados de vídeo | parcial | Se amplió la consulta inicial de 20 a 100. Los vídeos de Os Torakka y Rastremaos ya se procesaron; quedan más de 30 candidatos de otros canales para el lote siguiente. |
| `andaina nocturna Galicia` | 2026-09-27 | Primera tanda de 20 resultados | parcial | Se conservaron todos los resultados potencialmente relevantes; los claramente deportivos o diurnos no se vincularon. Continuar con nombres de eventos y localidades. |
| `edusam29 rastrexo` | 2026-09-27 | Primera tanda de hasta 50 resultados | parcial | 17 vídeos relevantes localizados: 14 nuevos vinculados, 2 ya conocidos y 1 pendiente. |
| `Rastreo Piñeiro San Lorenzo` | 2026-09-27 | Primera tanda de hasta 50 resultados | parcial | 7 vídeos del canal localizados: 6 de rastrexos ya resueltos y una introducción de las fiestas de San Lorenzo ajena al catálogo. |
| `Las Aventuras de Pin y Pon rastrexo` | 2026-09-27 | Primera tanda de hasta 50 resultados | parcial | 8 vídeos de rastrexos localizados: 6 nuevos vinculados, 1 ya conocido y 1 pendiente. |
| `Quemasver andaina terror` y búsquedas por año/edición | 2026-09-27 | Hasta 20 resultados por cada año 2014–2018 | parcial | 6 vídeos de O Camiño do Terror localizados. Se añadió una segunda promoción de la tercera edición como independiente; no apareció material inequívoco de la cuarta edición de 2018. |
| `Rastrexo de Fozara` / `Palomar Filmes rastrexo` | 2026-09-27 | Primeras tandas de hasta 50 resultados | parcial | 5 vídeos nuevos vinculados a 2013, 2014 y 2015; 3 vídeos de 2012 ya estaban publicados. |
| `Rastrexo de Pereiras` | 2026-09-27 | Primera tanda de hasta 50 resultados | parcial | 4 promociones nuevas de la quinta edición vinculadas; el tráiler de la cuarta ya existía. |
| `Cultural Verducido rastrexo` | 2026-09-27 | Primera tanda de hasta 50 resultados | parcial | Los 3 vídeos principales ya existían; se añadió la rueda de prensa del evento de 2026. |
| Búsquedas nominales de eventos 2014–2018 sin vídeos | 2026-09-27 | 16 consultas, hasta 10 resultados por consulta | parcial | Se revisaron cuatro eventos de 2014 y selecciones de 2015–2018. Se confirmaron 12 vídeos para ocho fichas; las consultas de Lira, Santa Eulalia 2014, O Segredo das Meigas, Arcos 2014, Maceira, Pexegueiro y O Camiño do Terror 2018 no dieron vídeos nuevos inequívocos. |
| `Faro de Vigo rastrexo` / `Hugo Pérez Cabaleiro rastrexo` | 2026-09-27 | Primeras tandas de hasta 50 resultados | parcial | No aparecieron vídeos de rastrexos adicionales a los ya vinculados. |
| Búsqueda web `site:youtube.com/watch ...` | 2026-09-27 | Sin resultados recuperables | bloqueada | El buscador devolvió límite temporal HTTP 429; se continuó directamente con YouTube y `yt-dlp`. |

## Canales revisados

| Canal | ID / URL | Revisado | Alcance | Estado | Continuación |
|---|---|---:|---|---|---|
| Rastremaos | [UCsG2KGtYC59UpHsj1jl7vcg](https://www.youtube.com/channel/UCsG2KGtYC59UpHsj1jl7vcg/videos) | 2026-09-27 | Pestaña Vídeos (3 visibles), búsquedas nominales y primeros 100 resultados de `Rastrexo` | parcial | Se localizaron y publicaron 11 vídeos del canal más uno publicado por Carlos con título de Rastremaos. Seguir por nombres de eventos. |
| Os Torakka | [UC-gMysX88rsaGJANe-J3yeA](https://www.youtube.com/channel/UC-gMysX88rsaGJANe-J3yeA/videos) | 2026-09-27 | Pestaña Vídeos (3 visibles), búsqueda de andainas, primeros 100 resultados de `Rastrexo` y búsquedas nominales | parcial | Se publicaron 25 vídeos de rastrexos del canal; en el lote 7 se añadieron Sanxenxo, Costeira, Torneiros, Celeiros, Cristiñade 2015/2016 y Amorín. La 3ª Andaina de Budiño continúa pendiente. |
| Faro de Vigo | [UCFZFZTzWwUk90WBklemXeNQ](https://www.youtube.com/channel/UCFZFZTzWwUk90WBklemXeNQ) | 2026-09-27 | Solo candidato hallado por `Rastrexo` | pendiente | Buscar dentro del canal por `rastrexo` y localidades. |
| Las Aventuras de Pin y Pon | [UCpyKzortN09B4amDcAvqOXw](https://www.youtube.com/channel/UCpyKzortN09B4amDcAvqOXw) | 2026-09-27 | Pestaña directa sin resultados; búsqueda nominal de hasta 50 resultados | parcial | 8 rastrexos localizados. Continuar con nombres de localidades y posibles vídeos no indexados. |
| edusam29 | [UC7izvxO_mEB8dhjW2atiqIw](https://www.youtube.com/channel/UC7izvxO_mEB8dhjW2atiqIw) | 2026-09-27 | Pestaña directa sin resultados; búsqueda nominal de hasta 50 resultados | parcial | 17 vídeos relevantes localizados, principalmente pruebas sueltas. Continuar desde búsquedas por evento. |
| Rastreo Piñeiro San Lorenzo | [UC5o2BdQ6CIP8ot-OuRJLLkw](https://www.youtube.com/channel/UC5o2BdQ6CIP8ot-OuRJLLkw) | 2026-09-27 | Pestaña directa sin resultados; búsqueda nominal de hasta 50 resultados | parcial | 7 vídeos del canal localizados; las ediciones I, II, III, V, VI y VII tienen vídeo. Buscar la IV y vídeos no indexados. |
| Quemasver | [UCAXGvD5aEkZoFwd8pOqr9_A](https://www.youtube.com/channel/UCAXGvD5aEkZoFwd8pOqr9_A) | 2026-09-27 | Pestaña directa bloqueada por el modelo de YouTube; búsqueda nominal y por cada año 2014–2018 | parcial | 6 vídeos de O Camiño do Terror localizados. No apareció material nuevo de 2018; continuar por variantes del nombre o desde vídeos relacionados. |
| Rastrexo de Fozara | [UCsdRfAu_4S5uFMqtLLX76LQ](https://www.youtube.com/channel/UCsdRfAu_4S5uFMqtLLX76LQ) | 2026-09-27 | Búsqueda nominal de hasta 50 resultados | parcial | 6 vídeos del canal localizados; combinados con Palomar Filmes cubren 2012–2015. |
| Rastrexo de Pereiras | [UCGkphAklX_GI7sf-dhdHZlQ](https://www.youtube.com/channel/UCGkphAklX_GI7sf-dhdHZlQ) | 2026-09-27 | Búsqueda nominal de hasta 50 resultados | parcial | 5 vídeos localizados: cuarta y quinta ediciones. |
| Cultural Verducido | [UCtGF0kiJf4G5Dj3I3TyyBnw](https://www.youtube.com/channel/UCtGF0kiJf4G5Dj3I3TyyBnw) | 2026-09-27 | Búsqueda nominal de hasta 50 resultados | parcial | 4 vídeos vinculados a las ediciones 2024–2026. |
| Palomar Filmes | [UCBBM3p8FevAKz0RKJF09TdA](https://www.youtube.com/channel/UCBBM3p8FevAKz0RKJF09TdA) | 2026-09-27 | Búsqueda nominal de hasta 50 resultados | parcial | 3 vídeos de Fozara localizados, todos publicados. |
| Anthony Rostron | [UCtb8bddE5m0TE0hD7nxwWOQ](https://www.youtube.com/channel/UCtb8bddE5m0TE0hD7nxwWOQ) | 2026-09-27 | Búsqueda nominal de hasta 50 resultados | parcial | 4 vídeos de Guláns localizados y publicados; un vídeo de queimada no se consideró rastrexo. |
| Rastrexo Arcos | [UCVFIsBlE2hQ91u9pEQcr3Xg](https://www.youtube.com/channel/UCVFIsBlE2hQ91u9pEQcr3Xg) | 2026-09-27 | Búsqueda nominal de hasta 50 resultados | parcial | 4 vídeos del Rastrexo de Arcos 2013 publicados; una ruta de acceso no se consideró vídeo de evento. |
| Sapoconchos Mutenroi | [UCNsGD6tmr-AemIZR78J4uzA](https://www.youtube.com/channel/UCNsGD6tmr-AemIZR78J4uzA) | 2026-09-27 | Búsqueda nominal de hasta 50 resultados | parcial | Vídeos de Budiño, Baredo, Villar, Herville y Taboexa publicados; dos pruebas permanecen ambiguas. |
| RastrexoVillar Rastrexador | [UCsqjxM9mOWgT_Tt4h657ITg](https://www.youtube.com/channel/UCsqjxM9mOWgT_Tt4h657ITg) | 2026-09-27 | Búsqueda nominal de hasta 50 resultados | parcial | 6 vídeos de la primera edición localizados y publicados. |
| chema jose maria | canal recuperado mediante búsquedas nominales | 2026-09-27 | Resultados del III Rastrexo de Torneiros | parcial | Se publicaron 3 vídeos de la colaboración de la organización de Areas en Torneiros 2016; continuar por nombres de otros eventos. |
| Cazafantasmas Team | canal recuperado mediante búsquedas nominales | 2026-09-27 | Resultados de Torneiros y Fornelos | parcial | Se publicó el Rastrexo Infantil de Torneiros 2016; seguir por eventos infantiles y revisar resultados del equipo. |

## Decisiones y candidatos para consultar con Carlos

### 1. Recopilatorio de varios rastrexos de 2017 — resuelto

- **ID:** `YmG8MgsKnYY`
- **URL:** https://www.youtube.com/watch?v=YmG8MgsKnYY
- **Título:** Rastremaos | Resumen rastrexos 2017 parte 1
- **Canal:** Rastremaos
- **Publicado:** 2017-08-18
- **Estado:** `publicado-sin-evento`
- **Decisión de Carlos (2026-09-27):** los recopilatorios se publican como vídeos independientes, sin relacionarlos con una ficha. Este reúne Romasanta, I Rastrexo Cidade Universitaria, Rastrexo Star Wars, III Rastrexo de Piñeiro, V Rastrexo de San Pedro, IV Rastrexo de Pereiras y III Rastrexo de Areas.
- **Fuente:** `_data/standalone-videos.json`.

### 2. Mini Rastrexo Verducido 2019

- **ID:** `NrzI-PxC18E`
- **URL:** https://www.youtube.com/watch?v=NrzI-PxC18E
- **Título:** MINI RASTREXO VERDUCIDO 2019 CON AS TARTARUGAS
- **Canal:** Las Aventuras de Pin y Pon
- **Publicado:** 2019-10-08
- **Estado:** `consultar-a-carlos`
- **Duda:** no se encontró una ficha de 2019 claramente correspondiente al Mini Rastrexo de Verducido.

### 3. III Rastrexo Infantil de Fornelos e Lourido

- **ID:** `otNSrjEgn4M`
- **URL:** https://www.youtube.com/watch?v=otNSrjEgn4M
- **Título:** Prueba del código III rastrexo infantil de Fornelos y Lourido
- **Canal:** edusam29
- **Publicado:** 2015-09-12
- **Estado:** `consultar-a-carlos`
- **Duda:** no aparece en el catálogo una ficha inequívoca de la tercera edición infantil; no debe confundirse con el II Rastrexo de Fornelos da Ribeira.

### 4. Prueba genérica del Rastrexo de Piñeiro

- **ID:** `v8Dmb5tD7vo`
- **URL:** https://www.youtube.com/watch?v=v8Dmb5tD7vo
- **Título:** Primera prueba rastrexo Piñeiro
- **Canal:** edusam29
- **Publicado:** 2016-07-10
- **Estado:** `consultar-a-carlos`
- **Posible ficha:** `calendarios/2016/ii-rastrexo-de-pineiro-divergente.njk`
- **Duda:** la fecha y el lugar encajan, pero el título y la descripción no indican edición ni temática.

### 5. Andaina nocturna de Parada de Outeiro

- **ID:** `kOPfG29NT0U`
- **URL:** https://www.youtube.com/watch?v=kOPfG29NT0U
- **Título:** Andaina Nocturna da mau de Xeitura
- **Canal:** INTERESANTES
- **Publicado:** 2025-08-29
- **Estado:** `consultar-a-carlos`
- **Duda:** la descripción sitúa la actividad en Parada de Outeiro y cita una fecha incoherente (`23/9/2025` como sábado). No hay ficha claramente asociable.

### 6. Andaina nocturna Castro Barreiro 2015

- **ID:** `PvtCok-mlKs`
- **URL:** https://www.youtube.com/watch?v=PvtCok-mlKs
- **Título:** Andaina nocturna
- **Canal:** Deiv
- **Publicado:** 2015-09-21
- **Estado:** `consultar-a-carlos`
- **Duda:** la descripción dice `Andaina nocturna Castro Barreiro 2015`, pero no se localizó una ficha de esa edición.

### 7. Andaina nocturna Os Mouchos

- **ID:** `zvCl6nWGF6E`
- **URL:** https://www.youtube.com/watch?v=zvCl6nWGF6E
- **Título:** Vuelve la andaina nocturna Os Mouchos
- **Canal:** La Región
- **Publicado:** 2025-09-08
- **Estado:** `consultar-a-carlos`
- **Duda:** actividad en Valdeorras organizada por Club Peña Trevinca; no existe una ficha coincidente en el catálogo.

### 8. O Camiño do Terror, Parada (vídeos de 2016)

- **IDs:** `NJpzVzv0kd8`, `jraaNaZF5ig`, `X7EWWm4OX3M`
- **URLs:**
  - https://www.youtube.com/watch?v=NJpzVzv0kd8
  - https://www.youtube.com/watch?v=jraaNaZF5ig
  - https://www.youtube.com/watch?v=X7EWWm4OX3M
- **Canal:** Quemasver
- **Publicados:** 2016-08-20, 2016-09-01 y 2016-09-19
- **Estado:** `consultar-a-carlos`
- **Duda:** corresponden a O Camiño do Terror en Parada, Nigrán, pero no se encontró una ficha de la edición de 2016.

### 9. III Andaina Nocturna O Camiño do Terror — resuelto

- **IDs:** `7-jtrZZp2zc`, `nkFYWJTrKMw`
- **URLs:**
  - https://www.youtube.com/watch?v=7-jtrZZp2zc
  - https://www.youtube.com/watch?v=nkFYWJTrKMw
- **Títulos:** III Andaina Nocturna O Camiño do Terror. Parada, Nigrán; Promo III Andaina Nocturna O Camiño do Terror Parada Nigrán
- **Canal:** Quemasver
- **Publicados:** 2017-09-01 y 2017-07-24
- **Estado:** `publicado-sin-evento`
- **Decisión de Carlos (2026-09-27):** publicarlos como independientes porque la edición abarca dos fichas diarias y no merece introducir rangos de fechas solo para este caso.
- **Mejora aplazada:** valorar al final si el modelo de eventos necesita rangos de fechas.
- **Fuente:** `_data/standalone-videos.json`.

### 10. 3ª Andaina de Budiño

- **ID:** `5qk9D8KF2WA`
- **URL:** https://www.youtube.com/watch?v=5qk9D8KF2WA
- **Título:** 3º Andaina Budiño (Os Torakka 2016)
- **Canal:** Os Torakka
- **Publicado:** 2016-05-20
- **Estado:** `consultar-a-carlos`
- **Duda:** en 2016 existe `Noite Cavernícola`, descrita como III Andaina Nocturna de Castro Barreiro, pero su fecha es 2016-10-08 y no hay datos suficientes para asegurar que sea el mismo evento.

### 11. Andaina Santa Compaña 2016

- **ID:** `x_oCKphwu0A`
- **URL:** https://www.youtube.com/watch?v=x_oCKphwu0A
- **Título:** Andaina Santa Compaña 2016
- **Canal:** Mónica dos Santos Mauricio Damas
- **Publicado:** 2016-09-11
- **Estado:** `consultar-a-carlos`
- **Duda:** la descripción cita AAVV A Lavandeira, organizadora de la ficha de 2017, pero no hay ficha de 2016.

### 12. I Rastrexo de Cristiñade 2014

- **IDs:** `VO3g3aMJKFg`, `e-lT_Ovfu38`, `Wkr-tPYZnSE`, `CRawKeswkNo`, `3NgbVRn14ts`
- **Publicado:** entre 2014-07-10 y 2014-10-31
- **Canales:** fotoimag y Jose Luis
- **Estado:** `consultar-a-carlos`
- **Duda:** los títulos y descripciones identifican la primera edición de Cristiñade de 2014, pero no existe una ficha correspondiente en el catálogo.

### 13. Rastrexo Oliveira 2013

- **IDs:** `z-WDker-HvQ`, `lgTGWP5RId0`
- **Título:** Rastrexo Oliveira 2013
- **Publicado:** 2014-05-26 y 2014-06-12
- **Estado:** `consultar-a-carlos`
- **Duda:** parecen grabaciones de la edición de 2013 publicadas al año siguiente; no existe ficha de Oliveira en 2013.

### 14. Rastrexo Oliveira 2014

- **IDs:** `21dWIjTCQHY`, `HycA3DVo5JY`
- **Publicado:** 2014-05-27 y 2014-08-19
- **Estado:** `consultar-a-carlos`
- **Duda:** uno anuncia explícitamente el IV Rastrexo de Oliveira para el 9 de agosto de 2014 y el otro muestra sus pruebas, pero no existe ficha de ese año.

### 15. Rastrexo de Taborda sin edición

- **ID:** `JJlMSKMu21A`
- **Título:** RASTREXO DE TABORDA
- **Publicado:** 2016-05-18
- **Canal:** Juan González Roade
- **Estado:** `consultar-a-carlos`
- **Duda:** se publicó antes del VII Rastrexo de Taborda de agosto de 2016 y no indica edición; podría corresponder a la sexta edición de 2015.

### 16. Rastrexo Remedios de Couso

- **ID:** `2JS9Ppu3SZQ`
- **Título:** Rastrexo Remedios
- **Publicado:** 2016-03-17
- **Canal:** Gabriel Soutullo
- **Estado:** `consultar-a-carlos`
- **Duda:** la descripción lo sitúa en los montes de Couso, Gondomar, pero no hay una ficha inequívoca de 2016.

### 17. Rastrexos de Moscoso 2016–2017

- **IDs:** `9FqNw-6CG9Q`, `ghM8Y5Qg-fI`
- **Títulos:** Rastrexo Halloween Moscoso 2016; Rastrexo de Samaín en Moscoso 2017
- **Canal:** Miscelanea Audiovisual
- **Estado:** `consultar-a-carlos`
- **Duda:** no existen fichas de Moscoso en el catálogo.

### 18. Rastrexo de Moreira 2014

- **ID:** `x9816WGz9EE`
- **Título:** Rastrexo de moreira parte 1
- **Publicado:** 2014-11-24
- **Estado:** `consultar-a-carlos`
- **Duda:** parece una edición anterior al III Rastrexo de Moreira de 2015, pero falta la ficha de 2014.

### 19. I Rastrexo Arantei-Porto

- **ID:** `abcd9RZMwOA`
- **Título:** I Rastrexo Arantei Porto
- **Publicado:** 2014-08-27
- **Estado:** `consultar-a-carlos`
- **Duda:** la descripción anuncia el evento para el 5 de septiembre, pero no existe ficha en el catálogo.

### 20. Rastrexo UMA

- **IDs:** `XtsRue56Uic`, `NOPrXSlfrGk`
- **Publicado:** 2014-07-28 y 2014-07-13
- **Canal:** Rocío Lago Veloso
- **Estado:** `consultar-a-carlos`
- **Duda:** los metadatos solo indican “Recopilación” y “5º aniversario”; no se identifica el evento ni la localidad.

### 21. Vídeo genérico de Piñeiro

- **ID:** `HpyuV-G6pco`
- **Título:** rastrexo
- **Publicado:** 2015-11-02
- **Canal:** Bili piñeiro
- **Estado:** `consultar-a-carlos`
- **Duda:** no contiene edición, lugar ni descripción suficientes.

### 22. Herville u Oliveira

- **ID:** `lRj3fc1PwQg`
- **Título:** Lito volando !! Rastrexo Oliveira ou Herville. Equipo Sapoconchos Mutenroi
- **Publicado:** 2017-09-26
- **Estado:** `consultar-a-carlos`
- **Duda:** el propio autor no recuerda si corresponde a Herville u Oliveira.

### 23. Prueba de cables sin evento

- **ID:** `bvKCU6XX49E`
- **Título:** Peligro, cables aceiro!!! Sapoconchos Mutenroi
- **Publicado:** 2017-09-28
- **Estado:** `consultar-a-carlos`
- **Duda:** la descripción solo dice que es una prueba típica de rastrexo y no identifica la edición.

### 24. Prueba de rodillos del Rastrexo de Fornelos

- **ID:** `j3_DFwv8Ypg`
- **URL:** https://www.youtube.com/watch?v=j3_DFwv8Ypg
- **Título:** Prueba de los rodillos en rastrexo de Fornelos
- **Canal:** Gabriel Ledo
- **Publicado:** 2015-08-05
- **Estado:** `consultar-a-carlos`
- **Posible ficha:** `calendarios/2015/ii-rastrexo-de-fornelos-da-ribeira.njk`
- **Duda:** la publicación es inmediatamente posterior al evento del 31 de julio y la descripción dice “Prueba el sabado noche”, pero no indica edición ni localidad suficientes para asegurar la asociación.

## Vídeos resueltos en el lote 1

| ID | Vídeo | Publicado | Canal | Resultado |
|---|---|---:|---|---|
| `9AES5BI7DJ4` | Así fue el Rastrexo de Moreira, en Ponteareas | 2015-09-11 | Faro de Vigo | Vinculado a `calendarios/2015/iii-rastrexo-de-moreira.njk` |
| `urh_Ts4wd6U` | Rastremaos \| III Rastrexo de Fornelos | 2016-08-06 | Rastremaos | Vinculado a `calendarios/2016/iii-rastrexo-de-fornelos.njk` |
| `vLwrMcciMxs` | Rastremaos \| II Rastrexo Marenum | 2016-10-24 | Rastremaos | Vinculado a `calendarios/2016/ii-rastrexo-marenum-san-salvador-de-tebra.njk` |
| `tTEAim5MZ00` | Video Promocional 4 ° Rastrexo de Areas 2018 | 2018-05-28 | chema jose maria | Vinculado a `calendarios/2018/14-07-2018-ponteareas-iv-rastrexo-de-areas.njk` |
| `w65uriwApuE` | Rastrexo Superheroes - La Fiebre Del Ocio | 2016-06-07 | La Fiebre Del Ocio | Vinculado a `calendarios/2016/i-rastrexo-vigo-os-superheroes.njk` |
| `06Ey_TwbF6o` | III RASTREXO PIÑEIRO - ERASE UNA VEZ EL CUERPO HUMANO (SPOT) | 2017-05-29 | Rastreo Piñeiro San Lorenzo | Vinculado a `calendarios/2017/erase-una-vez-el-cuerpo-humano.njk` |
| `8v3_9pB0uII` | Rastrexo Guláns 2015 | 2015-07-28 | Anthony Rostron | Vinculado a `calendarios/2015/iii-rastrexo-de-gulans.njk` |
| `3e3W-7fX_2k` | Prueba de la gallina II rastrexo de Fornelos | 2015-09-12 | edusam29 | Vinculado a `calendarios/2015/ii-rastrexo-de-fornelos-da-ribeira.njk` |
| `WmO_-5iVL0Q` | RASTREXO CAMOS 2019 ( CON AS TARTARUGAS ) | 2019-07-30 | Las Aventuras de Pin y Pon | Vinculado a `calendarios/2019/06-07-2019-nigran-iii-rastrexo-de-camos.njk` |
| `ggv4v-KIhao` | I Rastrexo Cidade Universitaria \| Vídeo Promocional | 2017-03-02 | sbugallo | Vinculado a `calendarios/2017/i-rastrexo-cidade-universitaria.njk` |
| `cebd8HG-fXM` | Rastrexo de Fozara 2013 (MINIPRECUELA MAMÁ) | 2013-08-19 | Palomar Filmes | Vinculado a `calendarios/2013/viii-rastrexo-de-fozara.njk` |
| `5Uj-GAMcS9I` | IV Rastrexo de Pereiras - Trailer Oficial | 2017-05-02 | Rastrexo de Pereiras | Vinculado a `calendarios/2017/iv-rastrexo-de-pereiras.njk` |
| `qVvLvocGY_M` | Rastrexo 2015 HD 720p | 2015-05-30 | fotoimag | Vinculado a `calendarios/2015/ii-rastrexo-de-cristinade.njk`; la descripción identifica el evento y la temática Regreso ao Medievo. |
| `j6h_fgkJep8` | V RASTREXO PIÑEIRO - RASTREXO INSURGENTE - VIDEO PROMOCIONAL | 2019-06-07 | Rastreo Piñeiro San Lorenzo | Vinculado a `calendarios/2019/13-07-2019-tomino-v-rastrexo-de-pineiro-insurgente.njk` |
| `YmG8MgsKnYY` | Rastremaos \| Resumen rastrexos 2017 parte 1 | 2017-08-18 | Rastremaos | Publicado sin evento en `_data/standalone-videos.json` por reunir varias ediciones. |

## Vídeos resueltos en el lote 2

- **Piñeiro:** promociones de 2015 (`d0owhll_4bI`), Divergente 2016 (`Os-IwnCDeoA`) y 2024 (`kYMC1jjt4uc`).
- **As Tartarugas / Pin y Pon:** Cristelos (`b4ZHXTvkXYE`), X Oliveira (`8_qjkDDPlBs`), Festivexe 2019 (`_C8KGZ8AehY`), Cesantes (`Ow1EanQdU9g`), Piñeiro Insurgente (`TmDsO7InT7o`) y Os Emigrantes de Barca de Loimil (`YbC5jBmi94E`).
- **edusam29:** Guláns 2016 (`ZMjy1qTYitk`); siete pruebas del III Guláns (`xZ54yXS50D8`, `V5PbdjV_W1Q`, `ESVuFegYpBI`, `A7EWQr3ty7M`, `V3y3j352mKg`, `SutjbIM50S8`, `uR_kg8kq9Ps`); tres pruebas de Cristiñade (`jXX2vwSR_jU`, `bdDBA5qQV44`, `de5U6DGwlEg`); Oliveira (`YcagyaW5VbM`); y dos pruebas de Xinzo (`-7dIIBTdI7Y`, `fTR_Relaam8`).
- **Descartado por ser ajeno al catálogo:** `oxN6_JlQm8Y`, introducción de las fiestas de San Lorenzo 2023, no de un rastrexo.

## Vídeos resueltos en el lote 3

- **Pereiras 2018:** cuatro promociones oficiales (`p36CBl9UuM8`, `Tib0hVddfSY`, `xMqZnEHQ_84`, `di_EvBUMeHk`).
- **Fozara:** vídeo oficial y spot de 2013 (`eM9QRH8BVA8`, `EcjOFpr3yI8`), promoción de 2014 (`gepDJXrvXEA`) y dos vídeos de 2015 (`EIo9KfgJzmA`, `A0TsffoYbjg`). La ficha de 2014 se corrigió de VIII a IX; se conservó su URL histórica.
- **Cultural Verducido:** rueda de prensa del VI Rastrexo Los Pitufos (`CpeNOGONgfo`).
- **Independientes:** promoción y vídeo principal de la III Andaina O Camiño do Terror 2017 (`nkFYWJTrKMw`, `7-jtrZZp2zc`).

## Vídeos resueltos en el lote 4

- **Os Torakka (16):** IV y III San Pedro de Batalláns; I Tameiga; II Areas; II Pereiras; Veteranos Tomiñeses; II Torneiros; II y I Piñeiro (dos circuitos en la primera edición); II Infantil Santa Eulalia; VII Oliveira; Couso; I Paramos; II Budiño; y XIV Pexegueiro.
- **Rastremaos y equipo (7):** VII Taborda; dos vídeos del II Soutolobre; II Virxe da Guía; I Viladesuso-Oia; I Vincios; e I Estás.
- **Piñeiro IV (1):** spot oficial `a3HnUKhjXro`, que completa las ediciones I–VII localizadas en el catálogo.

## Vídeos resueltos en el lote 5

- **Primera tanda (14):** Cristelos 2016; resumen de Cristiñade 2015; VI Oliveira; dos vídeos de Arcos 2013; cuatro de Villar 2015–2016; tres de Baredo 2017; Couso infantil; y Ponte a Fuxir.
- **Segunda tanda (13):** II Tameiga; tres vídeos de Guláns 2015/2018; II Torneiros; I Soutolobre; dos de Entenza; Mouriscados; Vincios 2018; dos de Budiño 2015; y Oia 2016.

## Vídeos resueltos en el lote 6

- **Arcos 2013:** resumen y prueba del patíbulo (`5nyiB1zwMiA`, `7pIbR36LgTc`).
- **Villar:** recorrido de 2017 (`g_en6dsG7Ds`) y tres pruebas adicionales de la primera edición (`8hK3dN_yv2k`, `vutNrLvTxLk`, `07vfIjXQxZ0`).
- **Sapoconchos Mutenroi:** Herville 2016 (`9dHD65tygJY`), tres vídeos adicionales de Budiño 2015 (`51lWM8_rx28`, `CjOo_vxx0i4`, `-eLvQsiK2u0`) y Taboexa 2017 (`3Ez_s6vpAAw`).

## Vídeos resueltos en el lote 7

- **Os Torakka (7):** I Sanxenxo (`-sZgC-WUsjQ`), segundo circuito del I Costeira (`uwkGnnJbFJs`), III Torneiros (`rCi_DRwD6KM`), VI Celeiros (`JuAFsoAM4Z0`), III y II Cristiñade (`Z2-enI3FQB4`, `zLDvtixXtDA`) e I Amorín (`mvfjX6jRQFE`).
- **Rastremaos (1):** III Torneiros (`I76OzGZvPyc`).
- **chema jose maria (3):** tres vídeos de la organización de Areas colaborando en el III Torneiros (`bhNodK3oMfA`, `XTRNm7hbbgE`, `-JltrgX2Zgs`).
- **Cazafantasmas Team (1):** I Rastrexo Infantil de Torneiros (`zH12VVg8f1U`).
- **Independiente (1):** segunda promoción pública de la III Andaina O Camiño do Terror (`krwJF87hyCk`), también multifecha.
- **Candidato conservado:** prueba de rodillos de Fornelos (`j3_DFwv8Ypg`), sin edición confirmable.

## Cola localizada para el lote 8

- Continuar las búsquedas nominales entre las fichas de 2014–2018 que siguen sin vídeo, empezando por los eventos no cubiertos de 2015 y 2016.
- Revisar Cazafantasmas Team y chema jose maria por nombres de eventos concretos.
- Buscar variantes de O Camiño do Terror 2018 y explorar vídeos relacionados de Quemasver; las consultas directas por año no ofrecieron resultados nuevos.
- Resolver con Carlos los veintidós grupos de candidatos antes de vincular los ambiguos.

## Inventario inicial: vídeos ya publicados antes del lote 1

| ID | Canal | Ficha |
|---|---|---|
| `k6izRWA_sqM` | Hugo Pérez Cabaleiro | `calendarios/2016/i-rastrexo-maria-solino.njk` |
| `SDSMgoTfOqk` | Rastremaos | `calendarios/2016/i-rastrexo-maria-solino.njk` |
| `BeaEtbJtl-w` | Os Torakka | `calendarios/2016/i-rastrexo-maria-solino.njk` |
| `GCFdINPM9AY` | Rastreo Piñeiro San Lorenzo | `calendarios/2023/2023-06-03-vi-rastrexo-pinheiro.njk` |
| `jjfuLsVLeuk` | Cultural Verducido | `calendarios/2024/2024-08-31-iv-rastrexo-solidario-verducido.njk` |
| `kz3y278-524` | Cultural Verducido | `calendarios/2025/2025-08-30-v-rastrexo-verducido.njk` |
| `NAFo107VFoQ` | Cultural Verducido | `calendarios/2026/verducido-los-pitufos.njk` |
| `lcYIZWjMIR0` | Rastrexo de Fozara | `calendarios/2012/vii-rastrexo-de-fozara.njk` |
| `unUobT50XZg` | Rastrexo de Fozara | `calendarios/2012/vii-rastrexo-de-fozara.njk` |
| `9uqagxm85rg` | Palomar Filmes | `calendarios/2012/vii-rastrexo-de-fozara.njk` |

## Próximo lote recomendado

1. Completar búsquedas nominales de eventos sin vídeo de 2015 y 2016.
2. Revisar Cazafantasmas Team y chema jose maria por evento y localidad.
3. Probar variantes de O Camiño do Terror 2018 y vídeos relacionados de Quemasver.
4. Resolver con Carlos los veintidós grupos de candidatos pendientes antes de vincular los ambiguos.
5. Al final de la investigación, valorar si compensa admitir rangos de fechas en eventos.
