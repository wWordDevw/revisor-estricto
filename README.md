# Revisor estricto

Una skill para Claude Code que revisa una tarea terminada antes de fusionarla o desplegarla. Un agente nuevo, que no
participó en el trabajo, busca lo que está mal; un guion calcula la nota de 1 a 5 y lleva la cuenta de lo que sigue abierto.

La nota no la pone la IA: sale de reglas fijas según lo que se encontró.

## Qué necesita

- Claude Code.
- Python 3.9 o más nuevo. No instala nada más.
- Git, para revisar un cambio. Sin git se pueden revisar archivos completos.

## Instalar

```bash
git clone https://github.com/wWordDevw/revisor-estricto.git
mkdir -p ~/.claude/skills
cp -r revisor-estricto/skills/revisor-estricto ~/.claude/skills/
```

En Windows, con PowerShell:

```powershell
git clone https://github.com/wWordDevw/revisor-estricto.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse revisor-estricto\skills\revisor-estricto "$HOME\.claude\skills\"
```

Para un solo proyecto, cópiala en `.claude/skills/` dentro de ese proyecto. Abre una sesión nueva de Claude Code después de copiarla.

## Usar

Dentro del proyecto, pídelo con tus palabras:

- «Pasa el revisor al último commit; el cambio toca pagos.»
- «Revisión estricta de la rama `descuentos`.»
- «¿Qué hallazgos del revisor siguen abiertos?»

Si solo quieres la revisión, dilo: «solo revisa, no corrijas».

| Nota | Qué significa |
|---|---|
| 5 | No encontró nada |
| 4 | Solo detalles menores |
| 3 | Un problema importante, o algo que no se pudo comprobar |
| 2 | Dos o más problemas importantes |
| 1 | Algo grave, o no cumple lo que se pidió |

## Adaptarlo a tu proyecto

Agrega un archivo `REVISOR.md` en la raíz del repositorio. Se incluye solo en cada revisión. Conviene decir:

- cómo se corren las pruebas;
- qué comandos **no** se deben ejecutar (los que mandan órdenes, pagos o correos, o tocan producción);
- las trampas conocidas del proyecto.

Se lee del commit anterior al cambio, así que un cambio no puede suavizar su propia revisión.

## Antes de confiar en él

- El revisor tiene la instrucción de no ejecutar nada con efecto real, pero es una instrucción, no un candado. En proyectos
  con dinero o producción, revisa en una carpeta sin claves reales.
- Puede equivocarse: comprueba cada hallazgo antes de corregirlo. No sustituye las pruebas ni a una persona en decisiones delicadas.
- El código que lee se procesa con tu cuenta de Claude, como en cualquier sesión de Claude Code.
- Los hallazgos se guardan en tu equipo, en `~/.local/share/revisor/`, una base por proyecto. No se suben a ningún lado.
- Cada revisión gasta uso de tu plan; con riesgo alto lanza dos revisores.

## Probar el guion

```bash
python3 -m unittest discover pruebas
```

## Licencia

MIT. Consulta [LICENSE](LICENSE).
