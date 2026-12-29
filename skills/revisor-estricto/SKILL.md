---
name: revisor-estricto
description: Use when a finished task or change needs a strict independent review with a 1-5 grade before merging, closing or deploying it, especially if it touches money, stock, permissions or data of others. Also when the user says "revisor", "pasa el revisor", "revisión estricta", "nota de la tarea", "califica la tarea", or asks which review findings are still open.
---

# Revisor estricto

Otra persona, en contexto nuevo, busca lo que está mal en una tarea terminada. Quien la hizo no se califica: el guion
calcula la nota con lo que se encontró y lleva la cuenta de lo que sigue abierto.

`$R` es `python3 <carpeta de esta skill>/scripts/revisor.py` (en Windows, `python`); escríbelo completo en cada comando,
desde la carpeta del proyecto. `TRABAJO` es la historia, el ticket o la rama (`PAGOS-12`); `T-1` es la tarea dentro de él.

## Pasos

1. **Riesgo.** `alto`: dinero, existencias, permisos, seguridad, datos ajenos o acciones reales que no se deshacen (una orden, un pago,
   un envío) → dos revisores. `normal` → uno. `bajo`: textos o
   estilo → uno. Si dudas entre dos, el mayor.
2. **Criterios.** De la petición original, comprobables con sí o no. Uno por regla.
3. **Encargo.**
   `$R encargo TRABAJO T-1 base..cabeza "criterio 1" "criterio 2" --riesgo alto > <tmp>/encargo.txt`
   Sin git, o para revisar archivos completos, en vez del rango va `archivos:ruta,otra/ruta`. No sirve una carpeta entera
   de cientos de archivos: elige los que hacen lo delicado.
4. **Revisor.** Lanza un agente nuevo (`general-purpose`, nunca `fork`: heredaría tu versión) con este mensaje y nada más:
   «Lee <tmp>/encargo.txt: es tu encargo completo. Cúmplelo tal como está. Escribe el JSON en <tmp>/revision-1.json, usa
   <tmp>/revisor-1/ para tus copias y responde solo «listo»».
   Con riesgo alto, lanza dos sin que uno sepa del otro. Si las pruebas usan una misma base de datos, uno tras otro, o
   cada uno con su base. No edites la carpeta mientras revisan.
5. **Guardar.** El archivo tal como lo dejó cada revisor, sin tocarlo:
   `$R guardar TRABAJO T-1 <tmp>/revision-1.json --por revisor-1 --riesgo alto`
   Si el usuario pidió solo la revisión, informa aquí y no corrijas.
6. **Corregir.** Lo grave y lo importante, venga del cambio o de antes. Cada corrección lleva una prueba que falla sin
   ella, y se busca el mismo error en el resto del código. Si crees que un hallazgo es falso, compruébalo y di por qué.
   Antes, junta las que son la misma falla (los dos revisores la vieron, o es la causa de un «No cumple»):
   `$R juntar 3 16,30`. Al cerrar la 3 se cierran todas:
   `$R resolver 12,15 corregido "a1b2c3d, test_no_se_paga_dos_veces"`
7. **Cumplimiento.** Verifica lo corregido con el modo corto (abajo).
8. **Cerrar.** `$R lista TRABAJO` tiene que decir `lista` antes de fusionar o desplegar.

Si la corrección cambia reglas de dinero, existencias o permisos, es otra tarea: vuelve al paso 3 con el rango nuevo.

## Los dos modos

| | Exploratorio (pasos 3 a 5) | Cumplimiento (después del paso 6) |
|---|---|---|
| Pregunta | ¿Qué está mal? | ¿Se cumplió lo que se pidió para darlo por arreglado? |
| Mira | todo el trabajo y lo que lo usa | solo las condiciones de cada falla corregida |
| Entrega | fallas, cada una con sus condiciones | sí o no por condición, con su prueba |
| Resultado | nota de 1 a 5 | `CUMPLE` o `DEVUELTO` |

Las condiciones las escribe quien halló la falla, nunca quien la corrige. Si una te parece equivocada, díselo al usuario;
no la cambies.

1. Corrige, haz commit y cierra con `resolver`.
2. `$R cumplimiento TRABAJO T-1 antes..despues > <tmp>/cumplimiento.txt`. El rango es solo el del arreglo.
3. Lanza un agente nuevo con el mensaje del paso 4 y este encargo, y guarda:
   `$R verificar TRABAJO T-1 <tmp>/cumplimiento.json --por verificador`
4. `DEVUELTO`: una condición no se cumple o apareció algo grave. Vuelve al 1; la siguiente vuelta trae solo lo pendiente.

Nota final: si una revisión `FINAL…` tuvo fallas serias y todo cumple, queda en 4, aparte de la del exploratorio. El 5 solo se
gana si el exploratorio no halló nada. Mientras algo esté devuelto o sin verificar, vale la del exploratorio.

El exploratorio responde un recorrido fijo de diez puntos (repetir, a la vez, pantalla vieja, alcance, otras puertas, límites,
después, datos previos, mensajes, pruebas). `guardar` rechaza uno incompleto, y «sin comprobar» baja la nota.

`lista` no da por terminada una falla seria corregida que nadie verificó.

## Nota

| Nota | Lo que causó el cambio |
|---|---|
| 5 | nada |
| 4 | solo menores |
| 3 | un importante, o un criterio sin comprobar |
| 2 | dos o más importantes |
| 1 | algo grave, o un criterio que no se cumple |

Con dos revisores vale la más baja. Corregir cierra el hallazgo pero no sube esta nota: mide cómo salió a la primera.
Lo que ya fallaba antes se corrige o se anota como deuda con permiso del usuario, y no baja la nota.

## Lo que falta

Además de fallas, el revisor sugiere hasta tres funciones fundamentales que no existen (por ejemplo, que nadie pueda saber
quién cambió un precio). Van aparte: no bajan la nota, no frenan la entrega y no se construyen por cuenta propia.

- `$R faltantes TRABAJO` las lista. Compruébalas antes de mostrarlas: si ya existe con otro nombre, `descartado`.
- Muéstraselas al usuario con el caso concreto y lo mínimo que lo resuelve; él decide si se hace, se pregunta o se descarta.
- Anota lo que diga: `$R decidir 4 aprobado "qué se decidió"`. Lo decidido no se vuelve a sugerir.
- Aprobada, es una tarea nueva. Si la petición ya la pedía, no es sugerencia: es una falla y sí cuenta.

## Al informar

Nota, qué funciones fundamentales faltan y esperan decisión, qué encontró en palabras de quien usa el sistema, qué se corrigió y qué sigue abierto (`$R reporte TRABAJO`).
Di también lo que ningún revisor pudo comprobar.

## Memoria entre tareas

El encargo incluye solo los errores que ya se escaparon en otras tareas del mismo proyecto. Lo propio del proyecto (cómo
correr pruebas, trampas conocidas, qué no se debe ejecutar) va en `REVISOR.md`, en la raíz del repositorio; lo que solo
vale en este equipo, en el archivo local que dice `$R ruta`. Los dos se agregan solos a cada encargo. `REVISOR.md` se toma
del commit base, así que un cambio no puede suavizar su propia revisión.
Si el mismo error aparece en dos tareas, propón una prueba general que lo impida en vez de confiar en el revisor.

## Errores comunes

- Contarle al revisor qué cambiaste, qué te preocupa o qué vio el otro: encuentra lo que le sugieres y deja de buscar.
- Lanzarlo con cambios a medias: revisa un commit cerrado.
- Bajar la gravedad de un hallazgo porque «es poco probable» o porque hay prisa.
- Decir «revisado» cuando un criterio quedó en `null`: nadie lo comprobó.
