# Laboratorio 7 · Respuestas · E0NN

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?
ETQ          SESIONES LLAMADAS_SEG MS_MEDIO CONCURRENCIA_LITTLE
---------- ---------- ------------ -------- -------------------
C01_N1              1          3.8    252.2                 1.0
C01_N2              2          8.7    226.8                 2.0
C01_N8              8          8.3    927.8                 7.7
Recomiendo 2 sesiones, porque ofrecen el mayor rendimiento y la menor latencia. La p95 no aparece en la tabla, por lo que habría que consultarla en caso C01 entender
2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
El evento que domina con 8 sesiones es resmgr:cpu quantum, que significa que las sesiones esperan su turno para utilizar la CPU. En Oracle Free, al disponer de 2 CPU, el exceso de sesiones provoca una cola de espera y aumenta la latencia
3. Comprueba la ley de Little (N = X · R) con tus tres medidas.
La ley de Little se cumple: con 1 sesión, \(3,8 \times 0,2522 = 0,96 \approx 1\); con 2 sesiones, \(8,7 \times 0,2268 = 1,97 \approx 2\); y con 8 sesiones, \(8,3 \times 0,9278 = 7,70 \approx 7,7\). Los resultados coinciden aproximadamente con la concurrencia observada

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).
Comparación de literales y variables de enlace: Con literales, las 5.000 llamadas tardaron 5.600 ms, con 5.065 hard parses y 1,12 ms por ficha. Con variables de enlace (BIND), tardaron 260 ms, con solo 28 hard parses y 0,052 ms por ficha. Por tanto, las variables de enlace redujeron el tiempo aproximadamente 21,5 veces y evitaron la mayoría de los análisis completos.
2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?
Por qué FORCE es un puente y qué ve el DBA: Con literales, el análisis consume el 86 % del tiempo y aparecen 514 SQL_ID distintos con la misma FORCE_MATCHING_SIGNATURE (14573098645096361820). Esto indica que son sentencias con textos distintos que podrían compartir cursor si se utilizaran variables de enlace. CURSOR_SHARING = FORCE sustituye automáticamente los literales por variables generadas por Oracle, aliviando el problema, pero no corrige el código de la aplicación y puede perjudicar la optimización cuando los valores tienen distinta selectividad. Por eso es un parche temporal, no la solución definitiva.

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
Con LEGADO, el informe tardaba 3.920 ms, escribía y leía 5.456 bloques de TEMP y ejecutaba la ordenación en 1 PASS (una pasada, con uso de TEMP). Tras eliminar el trigger y permitir la política AUTO, AUTO_COMPLETO tarda 1.050 ms, no utiliza TEMP y ejecuta la ordenación en modo OPTIMAL. El disparador T6.C04_LEGADO se ejecutaba al iniciar sesión y forzaba WORKAREA_SIZE_POLICY = MANUAL y SORT_AREA_SIZE = 1 MB, limitando la memoria disponible para ordenar.
2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
El TOP 100 solo necesita ordenar y conservar los primeros 100 resultados, por lo que su área de trabajo es pequeña y cabe en memoria: tarda 140 ms, no utiliza TEMP y su ejecución es OPTIMAL. El informe completo debe procesar y ordenar el millón de filas; necesita más memoria (48 MB en el diagnóstico inicial) y, con la configuración MANUAL de 1 MB, no puede hacerlo en memoria y recurre a TEMP. Tras cambiar a AUTO, dispone de memoria suficiente y la ordenación completa también pasa a OPTIMAL (63,7 MB estimados en tu última salida).

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
filter(TO_NUMBER("CODIGO_POSTAL")=:B1)
Este predicado aparece en el plan real de V1. El problema surge porque el parámetro p_cp estaba declarado como NUMBER, mientras que la columna CODIGO_POSTAL es de tipo texto (VARCHAR2). Oracle convierte implícitamente la columna mediante TO_NUMBER() para poder comparar ambos tipos. Al aplicar la conversión sobre la columna, impide utilizar directamente el índice IX_T6_PED_CP y realiza un TABLE ACCESS FULL.
2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?
Métrica	V1	V2
Lecturas por búsqueda	5.227	105 (objetivo: 95)
Latencia p95	115,2 ms	1,1 ms
Plan	TABLE ACCESS FULL	INDEX RANGE SCAN
V2 reduce considerablemente las lecturas y mejora la latencia. Su parámetro se declara con el tipo de la columna: p_cp T6.PEDIDO.CODIGO_POSTAL%TYPE
EXPLAIN PLAN no detectó el problema porque estima el plan sin ejecutar realmente la consulta y no conoce necesariamente el tipo real del parámetro enlazado. En cambio, DBMS_XPLAN.DISPLAY_CURSOR muestra el plan del cursor ejecutado, con los valores y tipos de los parámetros observados, permitiendo detectar la conversión implícita.

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
Antes de crear el grupo de columnas, el optimizador estimaba 3 filas (E-Rows), mientras que la ejecución real devolvía 56 filas (A-Rows). Después de crear el grupo de columnas, Oracle dispone de estadísticas sobre la combinación de CIUDAD y COMUNIDAD, por lo que puede estimar mejor la cardinalidad. La primera línea donde se separan E-Rows y A-Rows es la primera operación del plan, leyendo de dentro hacia fuera, donde las filas estimadas no coinciden con las reales.
2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?
Porque Oracle suponía que CIUDAD y COMUNIDAD eran independientes. Multiplicaba sus selectividades como si cualquier ciudad pudiera combinarse indistintamente con cualquier comunidad. Sin embargo, existe correlación entre ambas columnas.

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
Antes de actualizar las estadísticas:
- El optimizador estimaba 100 filas en CARRITO (E-Rows), pero había 200.000 reales (A-Rows).
- Eligió NESTED LOOPS, realizando unas 200.000 búsquedas en el índice PK_T6_PEDIDO y accesos a la tabla PEDIDO.
- Consumo: 212.000 buffers y 1.221 lecturas físicas.
Después de actualizar las estadísticas:
- El optimizador estimó 200.000 filas y obtuvo 200.000 reales.
- Eligió HASH JOIN, con lectura completa de PEDIDO y CARRITO.
- Consumo: 5.907 buffers y 3.322 lecturas físicas.
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?
La tarea automática recoge estadísticas durante la ventana nocturna de mantenimiento, que termina a las 02:00. La carga se realiza a las 03:00, por lo que las estadísticas quedan obsoletas después de esa ventana. Además, CARRITO pasa de 100 a 200.100 filas, con 200.000 inserciones, superando ampliamente el umbral de obsolescencia del 10 %.
Debe ser el propio proceso de carga quien recoja las estadísticas al finalizar la inserción, mediante DBMS_STATS.GATHER_TABLE_STATS, antes de que las consultas posteriores utilicen la tabla. Así el optimizador dispone de estadísticas representativas y puede elegir el plan adecuado.

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
Pendientes: recoger estadísticas sin publicarlas usando DBMS_STATS.SET_TABLE_PREFS(..., 'PUBLISH', 'FALSE') y DBMS_STATS.GATHER_TABLE_STATS. Se comprueba en DBA_TAB_PENDING_STATS si hay estadísticas pendientes.
Probar: utilizar las estadísticas pendientes en una sesión de prueba mediante DBMS_STATS.SET_TABLE_PREFS o la preferencia de sesión correspondiente, y comparar el plan y sus métricas antes de publicarlas.
Publicar: si el resultado es satisfactorio, publicar las estadísticas con DBMS_STATS.PUBLISH_PENDING_STATS. Se comprueba en DBA_TAB_STATISTICS y DBA_TAB_COL_STATISTICS.
Restaurar: si la publicación empeora el plan, recuperar una versión anterior con DBMS_STATS.RESTORE_TABLE_STATS. El historial se consulta en DBA_TAB_STATS_HISTORY. En tu ejecución, la retención es de 31 días y se restauró una versión anterior de PEDIDO.
Bloquear: proteger una tabla de trabajo con DBMS_STATS.LOCK_TABLE_STATS. Se verifica en DBA_TAB_STATISTICS, columna STATTYPE_LOCKED, que muestra ALL. Para permitir futuras recogidas se utiliza DBMS_STATS.UNLOCK_TABLE_STATS.
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?
Al intentar recoger estadísticas sobre PEDIDO bloqueada obtuve:
ORA-20005: object statistics are locked (stattype = ALL)
Si realmente hace falta actualizarlas, primero hay que desbloquear la tabla con DBMS_STATS.UNLOCK_TABLE_STATS('T6', 'PEDIDO'), ejecutar DBMS_STATS.GATHER_TABLE_STATS y, si se quiere mantener la protección, volver a bloquearlas con DBMS_STATS.LOCK_TABLE_STATS.

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
Antes: el panel utilizaba IX_T6_PED_ESTADO, con un coste estimado de 346 y aproximadamente 25.000 filas estimadas frente a 2.056 reales.
Después: el nuevo índice IX_T6_C14_PEND redujo el trabajo a 116 buffers (lecturas lógicas) y 10 lecturas físicas durante la prueba. El resultado publicado indica 118 lecturas lógicas por apertura y 0,4 ms.
La prueba se hizo creando el índice como INVISIBLE y ejecutando:
ALTER SESSION SET optimizer_use_invisible_indexes = TRUE;
Esto permitió que únicamente mi sesión utilizara el índice. Después restablecí la opción a FALSE y publiqué el índice para todos con:
ALTER INDEX T6.IX_T6_C14_PEND VISIBLE;
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?
El índice invisible genera prácticamente el mismo redo que el visible. Esto demuestra que INVISIBLE no significa que el índice deje de mantenerse: Oracle sigue actualizándolo durante las operaciones DML, aunque el optimizador no lo utilice por defecto. Por tanto, un índice invisible permite probar o retirar su uso por el optimizador, pero no elimina el coste de mantenimiento en las escrituras.


## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
SLI: latencia de las búsquedas de código postal, medida mediante el percentil 95 (p95).
SLO: p95 inferior a 20 ms.
Antes (V1): p95 de 89,6 ms, incumplía el SLO.
Después (V2): p95 de 1,71 ms, cumple el SLO.
Se comparó el intervalo AWR entre las instantáneas 16 y 17, utilizando los deltas de actividad. La instantánea 17 conserva el plan de V1 y permite compararlo con V2 tras repetir la misma carga.
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?
ASH: debía identificar las sesiones activas, la acción, el SQL y el evento de espera. En el diagnóstico inicial no devolvió muestras (no rows selected), por lo que no permitió identificar actividad mediante esa consulta.
AWR: identificó SQL_ID 0dbx7196jdajy como una sentencia problemática: 3.948 ejecuciones, 296,6 segundos acumulados y 5.158 lecturas por ejecución. AWR también conservó el plan de V1, que mostraba TABLE ACCESS FULL PEDIDO.
ADDM: cuantificó el problema. Las sentencias SQL principales representaban el 94,29 % de la actividad y señaló también throttling de CPU del Resource Manager (19,12 %). Recomendó SQL Tuning Advisor.
El único cambio fue corregir la aplicación para utilizar APP.BUSCAR_CP_V2, que recibe VARCHAR2, en lugar de APP.BUSCAR_CP_V1, que recibe NUMBER. La V2 permite el acceso mediante INDEX RANGE SCAN IX_T6_PED_CP. Se repitió la misma carga para comparar antes y después.

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
Situación	PLAN_HASH_VALUE	Lecturas por ejecución
Lunes     2691093566    423
Martes    2691093566	  423
Línea base SPM  	2691093566	  423
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?
La evolución ejecutó y comparó los planes mediante una tarea SPM (TASK_95), que terminó correctamente y sin errores. Sin embargo, no aceptó ningún plan nuevo: la línea base original continúa activa y aceptada (SQL_PLAN_0a27u7nan424b562b1c07). SPM protege el plan probado, pero no corrige la causa del cambio de comportamiento del optimizador.

## Parte G · Incidente 1 · INC-606
**Ticket (Atención al cliente, 11:30):** «La pantalla de pedidos por código postal vuelve a ir lenta, como en el INC-604.
- **Síntoma (con números):**
La búsqueda por código postal mediante buscar_cp_v2 tardaba 42,8 ms por ejecución y consumía 5.285 gets por ejecución (20 ejecuciones). El plan utilizado era el 2571571058, con TABLE ACCESS FULL sobre PEDIDO. El plan histórico eficiente era el 2982358210, con 93 gets por ejecución.
- **Playbook y pasos seguidos (herramientas y vistas):**
Se siguió el PB-2 · Una consulta va lenta y el RB-3 · Índices con red. Se ejecutó t6 top 5 gets t6_cp para identificar la sentencia y obtener su SQL_ID (53mx77snb43uw); después, t6 plan 53mx77snb43uw para inspeccionar el plan real, los binds y el histórico AWR; finalmente, t6 indices PEDIDO para comprobar el estado y la visibilidad de los índices. La información del índice se contrastó con la vista DBA_INDEXES.
- **Causa raíz:**
El índice IX_T6_PED_CP, sobre CODIGO_POSTAL, estaba en estado VALID, pero con visibilidad INVISIBLE. Por ello, el optimizador no lo consideraba y elegía un recorrido completo de la tabla (TABLE ACCESS FULL). El bind era VARCHAR2(30), por lo que no existía el problema de conversión implícita de C07.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
ALTER INDEX T6.IX_T6_PED_CP VISIBLE;
- **Verificación (archivo de evidencia con todo OK):**
Tras hacer visible el índice IX_T6_PED_CP, se repitió la prueba de buscar_cp_v2. La consulta recuperó el plan hash 2982358210, utilizando INDEX RANGE SCAN IX_T6_PED_CP y TABLE ACCESS BY INDEX ROWID BATCHED.
- **Prevención (qué evitaría que se repita):**
Antes de desplegar o modificar índices, comprobar STATUS y VISIBILITY en DBA_INDEXES.

## Parte G · Incidente 2 · INC-610
- **Síntoma (con números):**
Varias consultas de la aplicación cambiaron de plan y comenzaron a funcionar más lentamente. La búsqueda por código postal V2 utilizaba el plan hash 2571571058, con TABLE ACCESS FULL PEDIDO, 5.285 gets por ejecución y 42,8 ms por ejecución. El diagnóstico de t6 salud mostró AAS máximo de 0,01 con CPU_COUNT=2 y semáforo verde, por lo que no era un problema de saturación de CPU.
- **Playbook y pasos seguidos (herramientas y vistas):**
Se siguió el PB-3 · El plan cambió. Se ejecutaron t6 salud para revisar carga y esperas, t6 top para identificar consultas costosas, t6 top 5 gets t6_cp y t6 plan 53mx77snb43uw para analizar el plan real y su historial AWR. Se consultaron V$SYSTEM_PARAMETER para revisar los valores efectivos y V$SPPARAMETER para comprobar la configuración persistente. Se identificó optimizer_index_cost_adj con valor 3900 y SID='*'.
- **Causa raíz:**
El consultor había configurado optimizer_index_cost_adj=3900 de forma persistente. Este parámetro modifica el coste relativo de los accesos por índice, haciendo que el optimizador penalice esos accesos y pueda preferir recorridos completos de tabla. El cambio afectaba a la configuración común de la PDB y explicaba el empeoramiento de varias consultas.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE=BOTH;
- **Verificación (archivo de evidencia con todo OK):**
La búsqueda V2 recuperó el plan hash 2982358210, con INDEX RANGE SCAN IX_T6_PED_CP y TABLE ACCESS BY INDEX ROWID BATCHED. Los gets bajaron de 5.285 a 116 por ejecución y el tiempo medio de 42,8 ms a 2,6 ms. La comprobación final del valor predeterminado mediante SHOW PARAMETER y V$SYSTEM_PARAMETER debe conservarse en el archivo de evidencia. El nombre del archivo generado por incidente INC-610 verificar todavía no se ha compartido, por lo que no conviene inventarlo.
- **Prevención (qué evitaría que se repita):**
Documentar y autorizar los cambios de parámetros del optimizador; registrar sus valores antes y después; revisar V$SYSTEM_PARAMETER y V$SPPARAMETER después de intervenciones de consultoría; y ejecutar pruebas de regresión de planes sobre consultas críticas antes de dar por finalizado cualquier cambio de configuración.

## Parte G · Incidente 3 · INC-611
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
