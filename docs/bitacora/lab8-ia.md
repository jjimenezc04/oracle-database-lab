He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E037

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab8-ia.md (junto a lab8-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: los de los Labs 6 y 7 no se tocan.
- Si NO has usado IA: deja solo la línea «No he usado IA.» y borra la entrada de ejemplo.
- Si la has usado: borra la línea «No he usado IA.» y escribe UNA entrada por cada uso, con los 7 campos.
  Un campo vacío es una entrada incompleta (D3: −0,5 por entrada).
- Preguntar a la IA como tutor o corregir la ortografía de un texto propio está permitido: decláralo también.
  Si no copiaste código, escribe «no aplica» en «Código recibido» y en «Evidencia de ejecución» (no cuentan como vacíos).
  Los demás campos son siempre obligatorios.
- Una entrada con TODOS los campos vacíos (la de ejemplo sin tocar) no cuenta: se ignora.
- El código copiado de una IA puntúa si lo EJECUTAS en tu contenedor, lo EXPLICAS con tus palabras,
  dices para qué lo usaste y adjuntas aquí el código y el prompt LITERAL.
-->

## Entrada 1
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```Estoy realizando el caso C14 de concurrencia en Oracle. Propón una solución para que dos consultas de auditoría vean la misma fotografía de los datos aunque otra sesión confirme cambios durante el informe. Explica qué instrucción SQL debo utilizar y por qué.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```SET TRANSACTION READ ONLY;

VARIABLE t1 NUMBER
EXEC SELECT SUM(saldo) INTO :t1 FROM cuenta
EXEC DBMS_SESSION.SLEEP(3)
SELECT 'DIFERENCIA=' || (SUM(saldo) - :t1) AS cuadre FROM cuenta;

COMMIT;
```
- **Dónde lo usé (parte, script o pregunta):** 
Caso C14
- **Propósito (para qué lo necesitaba):**
Evitar que el informe de Auditoría obtuviera diferencias entre dos consultas cuando otra sesión realizaba y confirmaba un ingreso durante su ejecución. 
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 
- SET TRANSACTION READ ONLY; inicia una transacción de solo lectura y mantiene la misma fotografía de los datos durante toda ella.
- VARIABLE t1 NUMBER declara una variable para guardar la primera suma.
- EXEC SELECT SUM(saldo) INTO :t1 FROM cuenta calcula el total de saldos y lo guarda.
- EXEC DBMS_SESSION.SLEEP(3) espera tres segundos para simular el tiempo que tarda el informe.
- SELECT ... vuelve a sumar los saldos y calcula la diferencia respecto a la primera suma.
- COMMIT; termina la transacción de solo lectura.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** 
docs/bitacora/lab8/evidencia/casos/20261215T174915Z_C14_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261215T174925Z_C14_validar.txt



## Entrada 2
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```Explícame cómo consultar las transacciones activas de Oracle que están consumiendo undo. Dame una consulta SQL que muestre el SID, el usuario, el módulo y los bloques de undo utilizados, y explica cómo interpretar el resultado.

```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```SELECT
    s.sid,
    s.username,
    s.module,
    t.used_ublk AS bloques_undo,
    ROUND(t.used_ublk * 8192 / 1048576, 2) AS undo_mb
FROM v$session s
JOIN v$transaction t
    ON s.taddr = t.addr
ORDER BY t.used_ublk DESC;

```
- **Dónde lo usé (parte, script o pregunta):** 
Caso C06
- **Propósito (para qué lo necesitaba):** 
Identificar qué sesiones consumen más espacio de undo y detectar transacciones grandes que puedan provocar errores ORA-30036.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 
- v$session obtiene información de las sesiones conectadas.
- v$transaction muestra las transacciones activas.
- El JOIN relaciona cada sesión con su transacción.
- USED_UBLK indica los bloques de undo utilizados.
- La conversión permite visualizar el consumo aproximado en MB, suponiendo bloques de 8 KB.
- ORDER BY muestra primero las transacciones que más undo consumen.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** 
docs/bitacora/lab8/evidencia/casos/20261215T182206Z_C06_diagnosticar.txt




## Entrada 2
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text

```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql

```
- **Dónde lo usé (parte, script o pregunta):** 
- **Propósito (para qué lo necesitaba):** 
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** 
