# Marcebra — Llevar a Claude / Traer de Claude

Objetivo: que Mica y Agustina saquen lo que hay en Marcebra, lo trabajen con Claude (cuenta Team de Zebra) y lo vuelvan a meter. **Claude propone, no decide**: todo lo que vuelve es una propuesta que ellas aprueban cambio por cambio.

Seguí las reglas de `CLAUDE.md`. Cada fase en su commit. Sin `git push` hasta que Manu lo pida.

## Decisiones tomadas (no reabrir)

- **Viaja todo lo que la persona ve**: `tareas`, `fechas`, `campanias` (pauta), `temas` (incluye proyectos de la hoja de ruta), `reuniones`. Cada uno exporta solo lo que ya ve en la app.
- **No viajan**: `notas` (cumplimiento: Mica y Agus no deben ver las suyas), `imagenes` (van solo los links), `comentarios` se exportan de lectura pero no se pueden crear desde Claude (la regla de Firestore exige `de == miId()`).
- **Exportar**: cualquiera del equipo. **Traer**: solo Manu, Mica y Agustina (`esAdmin()`), y nunca en modo "Ver como".
- **Tope de tareas**: en la vista previa no bloquea, avisa. Si con lo tildado alguien pasa su tope, el aviso ofrece **"Subir tope de X a N"** (escribe en `config/equipo` como hoy) o destildar. Fuera de la vista previa, el tope sigue bloqueando como siempre.
- **Borrar**: sale destildado por defecto y en rojo. Si se tilda, doble confirmación al aplicar.
- **No se pisa a nadie**: cada documento viaja con una huella (`base`) de cómo estaba al exportar. Si al traer la huella no coincide, alguien lo cambió mientras tanto: se muestra "cambió mientras lo trabajabas", con lo de ahora y lo propuesto, y viene destildado.
- Sin colecciones nuevas, sin reglas de Firestore nuevas. Campo nuevo opcional `creadoCon: 'claude'` en lo que se crea desde una propuesta (si falta, no pasa nada).

## Formato de ida (lo que copia "Llevar a Claude")

Un bloque de texto: una línea de instrucciones para Claude + un JSON.

```
MARCEBRA · exportado por mica · 18/12/2026 13:30 · del 01/01/2027 al 31/01/2027
Trabajá esto según las instrucciones del proyecto Marcebra. Devolvé solo un bloque marcebraPropuesta.
{ "marcebra": 1,
  "exportado": "2026-12-18T13:30:00-03:00", "por": "mica",
  "rango": { "desde": "2027-01-01", "hasta": "2027-01-31" },
  "equipo": [ { "id": "luciano", "nombre": "Luciano", "rol": "Diseño principal", "tope": 5, "abiertas": 4 } ],
  "valores": { "estados": ["pedido","proceso","revision","aprobado","publicado"], "formatos": [...], "marcas": [...], "tipos": [...] },
  "tareas":    [ { "id": "...", "base": "h3k9", ...campos tal cual están en S } ],
  "fechas":    [ ... ], "campanias": [ ... ], "temas": [ ... ], "reuniones": [ ... ],
  "comentarios": [ { "tarea": "...", "de": "agus", "texto": "...", "resuelto": false } ] }
```

- `base` = hash corto de `JSON.stringify(limpio(o))` al momento de exportar.
- `equipo` incluye `freelancers` y la carga abierta actual, para que Claude pueda avisar topes.
- `valores` sale de las mismas listas que usa la app (no escribir a mano).
- Rango por fechas (`entrega` / `fecha` / fecha de la campaña); temas, proyectos y reuniones abiertos van siempre.
- Botones: **Copiar** (portapapeles) y **Descargar** (mismo texto en `.md`, para bloques largos).

## Formato de vuelta (lo que pega "Traer de Claude")

```
{ "marcebraPropuesta": 1,
  "cambios": [
    { "op": "modificar", "col": "tareas", "id": "...", "base": "h3k9",
      "campos": { "entrega": "2027-01-08", "responsables": ["salva"] },
      "motivo": "Luciano está al tope; Salva tiene lugar esa semana" },
    { "op": "crear", "col": "tareas", "campos": { "titulo": "...", ... }, "motivo": "..." },
    { "op": "borrar", "col": "fechas", "id": "...", "base": "...", "motivo": "..." } ],
  "avisos": [ "Con esto Luciano queda con 6, su tope es 5" ] }
```

- `modificar` trae **solo los campos que cambian** (se mezclan sobre el documento, no lo reemplazan).
- Se acepta pegado con texto alrededor o dentro de ```json```: buscar el primer `{` con `"marcebraPropuesta"` y parsear desde ahí.

## Fases

### Fase A — Llevar a Claude
- Botón en el menú (solo texto, sin ícono nuevo si no hace falta): "Llevar a Claude".
- Hoja/modal: rango (por defecto el mes que se está mirando), secciones tildables (todas tildadas), Copiar / Descargar.
- Respeta lo que la persona ve (producción no exporta temas, reuniones ni pauta si hoy no los ve).
- Probar: exportar un mes, pegar en Claude, que lo lea bien.

### Fase B — Traer de Claude: vista previa
- Botón "Traer de Claude" (solo `esAdmin()`, oculto en Ver como). Campo para pegar + "Subir archivo".
- Validar cada cambio: `col` permitida, campos conocidos para esa colección, ids de responsables en `EQUIPO`/`freelancers`, estados/formatos dentro de `valores`, fechas `AAAA-MM-DD`. Lo inválido se muestra con el motivo y no se puede tildar.
- Lista agrupada: 🟢 Nuevas · 🟡 Cambios (antes → después, campo por campo) · 🔴 A borrar · ⚠️ Cambió mientras lo trabajabas.
- Cada fila muestra el `motivo` de Claude y un tilde. Nuevas y cambios tildados por defecto; borrar y conflictos destildados.
- Arriba, los `avisos` de Claude + los avisos de tope que calcula la app con lo tildado (recalcular al tildar/destildar), con "Subir tope de X a N".
- Nada se escribe en esta fase.

### Fase C — Aplicar
- "Aplicar N cambios": si hay borrados tildados, doble confirmación.
- Mezclar en `S` (crear con id nuevo y `creadoCon: 'claude'`, modificar con `Object.assign` de `campos`, borrar sacando de `S`), después `guardar()` una sola vez.
- Volver a chequear la huella justo antes de aplicar (por si cambió con la vista previa abierta).
- `registrarAviso()`: "Mica aplicó 12 cambios de Claude (3 nuevas, 8 cambios, 1 borrada)".
- Probar: ida y vuelta completa en `localhost:5500`, a 390 px, con dos sesiones para forzar un conflicto.

## Para el proyecto de Claude (cuenta Team)
Las instrucciones para pegar en el proyecto "Marcebra" de la cuenta Team están en `docs/CLAUDE-PROYECTO-MARCEBRA.md`.
