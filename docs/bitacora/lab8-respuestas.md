# Laboratorio 8 · Respuestas · E037

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?
La sesión 182 (pantalla-ana) bloqueaba la cuenta 1, con estado INACTIVE, llevaba 49 segundos inactiva.
Había 3 sesiones esperando (SID 65, 67 y 183), todas con el evento enq: TX - row lock contention.
El bloqueador mantenía un bloqueo TX en modo X(6), impidiendo las transferencias.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261215T172341Z_C01_diagnosticar.txt
2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?
Subir el aislamiento no libera los bloqueos de una transacción abierta; reiniciar la base tampoco soluciona la causa del problema de forma adecuada. La solución inmediata es terminar la sesión bloqueadora con ALTER SYSTEM KILL SESSION ... IMMEDIATE, indicando SID y SERIAL#. MAX_IDLE_BLOCKER_TIME termina automáticamente las sesiones inactivas que mantienen bloqueos durante más tiempo del permitido.
Se configuró con valor 5 minutos (ALTER SYSTEM SET max_idle_blocker_time = 5).
Evidencias: docs/bitacora/lab8/evidencia/casos/20261215T172350Z_C01_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261215T172354Z_C01_validar.txt

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.
TX-00020015-0000034A-CE1992F3-00000000  37  177  X  -  58479  84  67  -  X  7586
TX-0006001D-00000320-CE1992F3-00000000  84   67  X  -   7586  37 177  -  X  58479
La sesión 177 (L1) tenía un bloqueo X sobre un recurso TX y esperaba otro que tenía la sesión 67 (L2).
La sesión 67 (L2) tenía el otro bloqueo X y esperaba el recurso que tenía L1. Se produjo un ciclo de esperas (ORA-00060).
Evidencia: docs/bitacora/lab8/evidencia/casos/20261215T172859Z_C02_diagnosticar.txt
2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?
Oracle deshizo únicamente la sentencia causante del interbloqueo, no toda la transacción de la sesión víctima. La transacción sigue abierta y la aplicación debe ejecutar ROLLBACK o COMMIT.
El orden fijo evita el ciclo porque todas las sesiones bloquean primero la cuenta con menor ID y después la de mayor ID (ORDER BY id_cuenta FOR UPDATE).
Así ninguna sesión puede tener un recurso mientras espera otro en orden inverso, evitando el interbloqueo.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261215T172923Z_C02_observar.txt y docs/bitacora/lab8/evidencia/casos/20261215T172916Z_C02_validar.txt

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?
El DELETE esperaba por el evento enq: TX - row lock contention, con REQUEST = S(4). La espera apuntaba a la tabla hija MOVIMIENTO mediante ROW_WAIT_OBJ#, aunque la cuenta 10003 no tenía movimientos. La causa era la FK FK_MOV_CUENTA sin índice en MOVIMIENTO.ID_CUENTA.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261215T173606Z_C03_diagnosticar.txt
2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?
Antes del índice, el DELETE seguía esperando; la evidencia no proporciona su tiempo exacto de duración. Después de crear IX_MOV_CUENTA, el DELETE terminó en 0,00 segundos. Se creó con ONLINE para permitir que continuara el DML mientras se construía el índice, sin bloquear las operaciones de la tabla.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261215T173613Z_C03_solucionar.txt, docs/bitacora/lab8/evidencia/casos/20261215T173628Z_C03_validar.txt

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.
El saldo esperado era 1300 (1000 + 3 × 100), pero se obtuvo 1200: se perdió un ingreso de 100.
I1: lee 1000 ─────────────── escribe 1100 ─ COMMIT
I2:      lee 1000 ───────────────── escribe 1100 ─ COMMIT
I3:           lee 1100 ───────────────── escribe 1200 ─ COMMIT
I1 e I2 calcularon el saldo usando el mismo valor inicial; la escritura posterior de I2 sobrescribió la de I1. Por eso solo se reflejaron dos incrementos.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261215T173911Z_C04_entender.txt y docs/bitacora/lab8/evidencia/casos/20261215T173914Z_C04_diagnosticar.txt
2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.
- SELECT ... FOR UPDATE (pesimista): bloquea la fila al leerla y serializa los ingresos. Evita la actualización perdida, pero genera esperas y reduce la concurrencia sobre esa fila.
- UPDATE ... SET saldo = saldo + x (atómico): suma directamente en la base de datos sin leer y calcular previamente el saldo. Evita sobrescrituras y simplifica el código; las operaciones concurrentes sobre la fila también pueden esperar.
- Control optimista con versión: actualiza con WHERE version = :v_leida e incrementa la versión. Evita sobrescribir cambios ajenos sin bloquear durante la lectura, pero si otra operación modificó la fila, la actualización afecta a cero filas y hay que gestionar el reintento o el conflicto.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?
La tabla PAGO_PENDIENTE estaba bloqueada por la sesión 177, con MODULE = L8-C09, ACTION = cobros y LOCKED_MODE = RX(3) (Row Exclusive). El parámetro DDL_LOCK_TIMEOUT valía 0, por lo que el ALTER TABLE no esperaba y fallaba inmediatamente con ORA-00054.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261215T174309Z_C09_diagnosticar.txt
2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?
l segundo cobrador, usando SKIP LOCKED, obtuvo los pagos 3, 4, 5 y 6; omitió los pagos 1 y 2, que estaban reservados por el primer cobrador. Con DDL_LOCK_TIMEOUT = 60, el ALTER TABLE esperó 5,09 segundos hasta que terminó el cobro y consiguió el bloqueo.
- NOWAIT: intenta obtener el bloqueo inmediatamente; si está ocupado, devuelve ORA-00054.
- WAIT n: espera hasta n segundos por las filas bloqueadas; si no se liberan, devuelve un error.
- SKIP LOCKED: no espera por las filas bloqueadas; las omite y devuelve las disponibles.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?
Antes del arreglo: 501 = 1.000 €, 502 = 1.000 € y 503 = 0 €.
Después del arreglo: 501 = 900 €, 502 = 1.100 € y 503 = 0 €, registrándose la comisión como pendiente.
ROLLBACK TO SAVEPOINT deshace únicamente las operaciones posteriores al punto de guardado y conserva las anteriores.
La transacción sigue abierta porque no ejecuta ni COMMIT ni ROLLBACK completo.
Evidencias: 20261215T171920Z_C13_entender.txt y 20261215T171954Z_C13_validar.txt.
2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?
S2 siguió esperando porque ya estaba encolada esperando el bloqueo de la fila 502 y no se desbloqueó tras el ROLLBACK TO; tuvo que finalizar la transacción de S1.
S3, al ser una sesión nueva, pudo obtener la fila 502 inmediatamente mediante SELECT FOR UPDATE NOWAIT.
La tabla tenía un bloqueo TM RX(3), ROW EXCLUSIVE, adquirido por el UPDATE.
SHARE NOWAIT solicita S(4), incompatible con RX(3), y produce ORA-00054; ROW SHARE solicita RS(2), compatible con RX(3), y se concede.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261215T171942Z_C13_diagnosticar.txt.

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?
La diferencia fue:
- READ COMMITTED: DIFERENCIA = 500. Cada SELECT ve los datos confirmados al comenzar esa sentencia. La segunda suma ya incluye el ingreso de 500 €.
- SERIALIZABLE: DIFERENCIA = 0. Ambas consultas ven la misma fotografía de los datos al inicio de la transacción.
- READ ONLY: DIFERENCIA = 0. También mantiene la misma fotografía durante toda la transacción, pero además prohíbe modificar datos.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261215T174906Z_C14_entender.txt, docs/bitacora/lab8/evidencia/casos/20261215T174913Z_C14_diagnosticar.txt
2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?
El UPDATE dentro de READ ONLY produjo ORA-01456: no se pueden realizar operaciones INSERT, DELETE o UPDATE dentro de una transacción de solo lectura.
Alargarla tiene el riesgo de necesitar versiones antiguas de los bloques mediante UNDO para mantener la fotografía inicial. Si el UNDO necesario deja de estar disponible, puede producirse ORA-01555 (snapshot too old). En la práctica, UNDO_RETENTION era de 900 segundos y el tablespace era UNDOTBS1.
Evidencias: docs/bitacora/lab8/evidencia/casos/20261215T174913Z_C14_diagnosticar.txt, docs/bitacora/lab8/evidencia/casos/20261215T174929Z_C14_observar.txt

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?
Antes de la corrección, el tablespace UNDO_L8 tenía 10 MB, no era autoextensible (AUTOEXTENSIBLE = NO) y UNDO_RETENTION era de 900 segundos. El informe falló a los 20,23 segundos, tras leer una fila, con ORA-01555.
En V$UNDOSTAT, SSOLDERRCNT = 1 confirma un error ORA-01555 en ese intervalo. MAXQUERYLEN = 0 indica que no se registró una duración máxima de consulta en esa franja; no significa que el informe durase cero segundos. La retención ajustada llegó a 49 segundos.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261215T181644Z_C05_entender.txt
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?
El error lo sufre el lector, es decir, el informe de cierre, porque necesita reconstruir la fotografía consistente de los datos y el UNDO necesario ya se ha reutilizado. Lo provoca la presión de escritura de la otra sesión, que actualiza y confirma repetidamente lotes sobre MOVIMIENTO, generando consumo y reutilización de UNDO.
RETENTION GUARANTEE no es gratis porque impide reutilizar el UNDO no expirado antes de cumplir la retención. Si falta espacio, las transacciones escritoras pueden fallar con ORA-30036 por no poder extender el segmento de UNDO.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261215T181644Z_C05_entender.txt

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
Bloques y MB de undo necesarios
- Undo consumido por la carga: 5.651 bloques, equivalentes a 44,1 MB (USED_UBLK).
- Tamaño del tablespace cuando falló: UNDO_L8 tenía 10 MB, fijo y sin autoextensión.
- El diagnóstico mostró 8,4 MB UNEXPIRED y solo 0,6 MB EXPIRED. Por eso no había espacio suficiente para ampliar el segmento de undo y se produjo ORA-30036.
Tras ampliar el fichero a 200 MB y activar AUTOEXTEND, la carga de 200.000 filas se completó.
2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?
Si se divide la carga en lotes y se ejecuta COMMIT después de cada uno, cada lote confirmado se vuelve permanente. Si falla un lote posterior, ya no se puede hacer ROLLBACK de los anteriores: se pierde la atomicidad de la carga completa y solo se puede deshacer el lote que siga sin confirmar.
Lo aceptaría cuando:
- La carga sea muy grande y necesite limitar el consumo máximo de undo.
- Se permita procesar parcialmente los datos.
- Exista un mecanismo de recuperación, como registrar el último lote confirmado y poder reanudar sin duplicar operaciones.
- La aplicación admita explícitamente resultados parciales.

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
- Cuenta 1: 1111. Sobrevivió porque el UPDATE se confirmó con COMMIT antes de la caída. Oracle garantizó su durabilidad mediante redo.
- Cuenta 2: 1000. Volvió al valor original porque su actualización estaba pendiente, sin COMMIT. Durante la recuperación, Oracle deshizo ese cambio utilizando undo.
Línea del alert log que lo prueban:
Crash Recovery excluding pdb 2 which was cleanly closed.
Started redo application at
Completed redo application of 101.81MB
Completed crash recovery at
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?
- Roll forward (redo): Oracle, mediante la recuperación de instancia coordinada por SMON, reaplica los cambios registrados en los redo logs en línea para reconstruir los bloques hasta el estado correspondiente al momento de la caída. Rehace tanto cambios confirmados como no confirmados.
- Rollback (undo): después de aplicar redo y abrir la base, Oracle utiliza la información de undo para deshacer las transacciones que no llegaron a confirmarse. Así, la cuenta 2 vuelve a 1000.
No hubo que restaurar copias de seguridad porque los ficheros de datos seguían disponibles y el problema fue una caída de instancia, no la pérdida o corrupción de archivos. Bastó con STARTUP: Oracle realizó automáticamente la recuperación de instancia usando redo en línea y undo, sin necesitar archivelogs.

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
El SCN anotado fue 11476239: antes del DELETE había 20 movimientos, después quedaron 0 y se recuperaron los 20 mediante AS OF SCN. Se podían recuperar mientras el undo conservara las versiones antiguas; UNDO_RETENTION = 900 segundos (15 minutos) no lo garantizaba.
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?
Con TEMP_UNDO_ENABLED = FALSE se generaron 124.708 bytes de redo y con TRUE, solo 280 bytes. Al cambiar el tablespace, los 10 segmentos antiguos de UNDOTBS1 quedaron OFFLINE y los 10 nuevos de UNDO_L8B, ONLINE.

## Parte D · Incidente 1 · INC-806
- **Síntoma (con números):**
Tres ingresos simultáneos de 100 € sobre un saldo inicial de 1000 € dejaban 1200 € en vez de los 1300 € esperados.
- **Pasos del PB-8 seguidos (herramientas y vistas):**
Romper, pistas y verificar; consulta del procedimiento mediante DBA_SOURCE para localizar el error.
- **Causa raíz:**
Actualización perdida (lost update). El procedimiento leía el saldo, esperaba un segundo y después escribía el resultado calculado con un valor posiblemente obsoleto.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
CREATE OR REPLACE PROCEDURE U8.INGRESAR (p_cuenta NUMBER, p_importe NUMBER) AS BEGIN UPDATE U8.CUENTA SET saldo = saldo + p_importe WHERE id_cuenta = p_cuenta; COMMIT; END; Elegí la actualización atómica porque suma directamente sobre el saldo actual y evita sobrescribir cambios concurrentes.
- **Verificación (archivo de evidencia con todo OK):**
evidencia: docs/bitacora/lab8/evidencia/incidentes/20261215T190529Z_INC-806_verificar.txt
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
Mantener actualizaciones atómicas o bloquear la fila con SELECT FOR UPDATE. Acepto posibles esperas por bloqueo de fila para garantizar la consistencia.

## Parte D · Incidente 2 · INC-808
- **Síntoma (con números):**
La vista U8.V_CAMPANA devolvía 0 clientes en lugar de los 600 esperados.
- **Pasos del PB-8 seguidos (herramientas y vistas):**
Romper, pistas y verificar; consultas a U8.SEGMENTO_VETADO y DBA_VIEWS para inspeccionar los datos y la definición de la vista.
- **Causa raíz:**
Uso de NOT IN en una subconsulta que contenía un NULL. Por la lógica de tres valores de SQL, la condición no seleccionaba ninguna fila.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
CREATE OR REPLACE VIEW U8.V_CAMPANA AS SELECT c.id_cliente, c.nombre FROM U8.CLIENTE c WHERE c.segmento IS NOT NULL AND NOT EXISTS (SELECT 1 FROM U8.SEGMENTO_VETADO v WHERE v.segmento = c.segmento); Se sustituyó NOT IN por NOT EXISTS y se excluyeron expresamente los clientes sin segmento. Así se conserva el NULL de la tabla de vetados.
- **Verificación (archivo de evidencia con todo OK):**
docs/bitacora/lab8/evidencia/incidentes/20261215T191630Z_INC-808_verificar.txt
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
Preferir NOT EXISTS para subconsultas de exclusión y controlar explícitamente los valores NULL. Acepto una condición adicional (IS NOT NULL) para respetar la regla de negocio de Marketing.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
