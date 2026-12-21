# Marcebra — Subir entrega (archivos al Drive de Zebra)

Objetivo: que diseño y edición suban sus entregas desde Marcebra y los archivos queden **siempre** a nombre de
`zebraclubcito@gmail.com`. Todo en el navegador: Google Identity Services (token client) + Drive API v3.
Sin backend, sin Blaze.

Seguí las reglas de `CLAUDE.md`. Cada fase en su commit. Sin `git push` hasta que Manu lo pida.

## Decisiones tomadas (no reabrir)

- La subida se hace con la cuenta `zebraclubcito`. El equipo inicia sesión con esa cuenta solo para Drive;
  su sesión de Marcebra (Firebase) sigue siendo la propia.
- Scope `https://www.googleapis.com/auth/drive`. Se acepta la pantalla de "app no verificada".
- Al obtener el permiso se consulta `about.user.emailAddress`. Si no es `zebraclubcito@gmail.com`: se revoca el
  permiso y se muestra "Iniciá sesión con la cuenta de Zebra (zebraclubcito), no con la tuya". Nunca se sube con otra cuenta.
- El token vive solo en memoria (ni Firestore, ni localStorage, ni registros).
- No se crean carpetas solas: solo con "+ Nueva carpeta".
- Nunca se sobrescribe: si el nombre existe en la carpeta, sufijo `(AAAA-MM-DD HH.MM)` antes de la extensión.
- Subir no cambia el estado de la tarea. Quitar un link de la tarea no borra el archivo del Drive.

## Pasos de consola (los hace Manu, una sola vez)

Entrá con la cuenta dueña del proyecto de Firebase.

1. **Proyecto.** Abrí https://console.cloud.google.com y arriba a la izquierda elegí el proyecto **zebra-mkt**
   (es el mismo de Firebase).
2. **Habilitar Drive.** Menú ☰ → *APIs y servicios* → *Biblioteca* → buscá **Google Drive API** → *Habilitar*.
3. **Pantalla de consentimiento.** Menú ☰ → *APIs y servicios* → *Pantalla de consentimiento de OAuth*
   (puede aparecer como *Google Auth Platform*). Fijate en **Público / Audience** el *Estado de publicación*:
   - Si dice **En producción**: no toques nada. No agregues el permiso de Drive en *Acceso a los datos*
     (eso pide verificación); la app lo pide sola y Google muestra el aviso de "no verificada".
   - Si dice **Prueba / Testing**: en *Usuarios de prueba* tocá *+ Agregar usuarios* y sumá `zebraclubcito@gmail.com`.
   - No cambies nombre ni logo de la app: eso también dispara verificación.
4. **ID de cliente.** Menú ☰ → *APIs y servicios* → *Credenciales* → *+ Crear credenciales* → *ID de cliente de OAuth*.
   - Tipo de aplicación: **Aplicación web**. Nombre: `Marcebra Drive`.
   - *Orígenes autorizados de JavaScript* → agregá estas tres (sin barra ni ruta al final):
     - `https://zebraclubvcp.github.io`
     - `http://localhost:5500`
     - `http://localhost`
   - *URI de redireccionamiento autorizados*: dejalo vacío.
   - *Crear*. Copiá el **ID de cliente** (termina en `.apps.googleusercontent.com`). No es secreto: va en el código.
     El *secreto del cliente* no hace falta, no lo compartas.
   - Los orígenes pueden tardar de 5 minutos a un par de horas en funcionar.
5. **Cuenta zebraclubcito.** Si tiene verificación en dos pasos con el celular de una sola persona, el resto del
   equipo no va a poder entrar. Definí cómo lo manejan (código de respaldo, celular compartido, etc.).

## Fase 0 — Prototipo (`docs/prueba-drive.html`)

Página aparte, no toca `index.html`. Abrir en `http://localhost:5500/docs/prueba-drive.html`.

Qué probar, en orden:
1. Pegar el ID de cliente.
2. *Iniciar sesión* con **tu cuenta personal** → tiene que rechazarla con el mensaje de "cuenta de Zebra".
3. *Iniciar sesión* con **zebraclubcito** → aviso de app no verificada: *Configuración avanzada* → *Ir a … (no seguro)*,
   y **tildar** el permiso de Drive → "Conectado como zebraclubcito@gmail.com".
4. Navegar carpetas (migas de pan, filtro) y crear una con *+ Nueva carpeta*.
5. Subir un MP4 de ~500 MB: progreso por archivo y total. Probar *Cancelar* y *Reintentar*.
6. Subir el mismo archivo otra vez a la misma carpeta → tiene que quedar con sufijo de fecha y hora.
7. En Drive (con zebraclubcito): el archivo y la carpeta tienen que figurar con dueño "yo".

Si algo falla, copiar lo que dice el cuadro **Registro** (no muestra el token).

## Decisiones para después de la Fase 0 (tomadas por Manu)

1. **Recientes**: son del equipo (las mismas 6 para todos), no de cada persona.
2. **Links**: colección nueva **`entregas`**, un documento por archivo subido. Sus reglas van en `docs/REGLAS.md`.
3. **Registro**: comentario automático en la conversación de la tarea ("Salvador subió 3 archivos") que avisa a quien
   pidió. No cuenta como pendiente (`pendiente: false`).
4. **Link para revisión**: si la tarea no tiene `link`, se completa con el link de la carpeta. El estado no cambia.
5. **Quitar links**: Manu, Mica y Agus.

## Estado

Falta que Manu cree el ID de cliente en la consola y pruebe la Fase 0.

## Fases siguientes (se detallan después de la Fase 0 y de las respuestas abiertas)

- **Fase 1 — Conexión y selector de carpetas en Marcebra**: módulo Drive dentro de `index.html`, selector con migas,
  filtro, "buscar en subcarpetas" (hasta 3 niveles), "+ Nueva carpeta", barra fija "Se sube a: …", Recientes (6),
  ajuste "Carpeta raíz" (Manu, Mica, Agus).
- **Fase 2 — Subir entrega**: botón en el detalle de la tarea, cola de archivos con progreso, cancelar, reintentar;
  la tarea recuerda su carpeta.
- **Fase 3 — Links y registro**: links de cada archivo y de la carpeta en la tarea, registro "Salvador subió 3 archivos",
  quitar links (Manu, Mica y Agus). Reglas de Firestore en `docs/REGLAS.md`.
