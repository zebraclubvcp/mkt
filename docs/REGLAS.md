# Reglas de Firestore para pegar

Cada fase que suma una colección deja acá su bloque. Se pegan a mano en la consola de Firebase
(**Firestore Database → Reglas**), **sin borrar las reglas que ya están**, y se toca **Publicar**.
Hacerlo antes del `git push` de esa fase.

## Fase 1 — `comentarios`

Pegá este bloque **adentro** de `match /databases/{database}/documents { … }`, al lado de los otros
`match` (por ejemplo, justo antes de la última `}`).

```
    match /comentarios/{id} {
      // Mail de Google → persona del equipo (los mismos de EQUIPO en index.html).
      function miId() {
        return request.auth == null ? '' : {
          'manucontreras3@gmail.com': 'manu',
          'colanskymica@gmail.com': 'mica',
          'agustinan.contacto@gmail.com': 'agus',
          'luchixo34@gmail.com': 'luciano',
          'salvacontre.c@gmail.com': 'salva',
          'bishelsalexismaximiliano@gmail.com': 'maxi',
          'maxterom@gmail.com': 'santi'
        }.get(request.auth.token.email.lower(), '');
      }
      function esEquipo() { return miId() != ''; }
      function esAdmin() { return miId() in ['manu', 'mica', 'agus']; }

      // Leer: cualquiera del equipo.
      allow read: if esEquipo();
      // Crear: solo a nombre propio, y sin venir ya resuelto.
      allow create: if esEquipo()
        && request.resource.data.de == miId()
        && request.resource.data.resuelto == false;
      // Resolver un pendiente: quien lo pidió o a quien se le pidió. Solo cambia los campos de "resuelto".
      allow update: if miId() in [resource.data.de, resource.data.para]
        && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['resuelto', 'resueltoPor', 'resueltoTs'])
        && request.resource.data.resueltoPor == miId();
      // Borrar: cada uno lo suyo. Manu, Mica y Agustina también, porque al borrar una tarea se borran sus comentarios.
      allow delete: if miId() == resource.data.de || esAdmin();
    }
```

**Si se suma alguien al equipo** (o cambia un mail), hay que agregarlo también en la lista de `miId()`.

## Fase 2 — `config/equipo` (topes de tareas)

Mismo lugar que el bloque anterior: adentro de `match /databases/{database}/documents { … }`.
Todos los del equipo lo leen; solo Manu, Mica y Agustina cambian los topes.

```
    match /config/{doc} {
      function miMail() { return request.auth == null ? '' : request.auth.token.email.lower(); }
      function esEquipo() {
        return miMail() in ['manucontreras3@gmail.com', 'colanskymica@gmail.com', 'agustinan.contacto@gmail.com',
          'luchixo34@gmail.com', 'salvacontre.c@gmail.com', 'bishelsalexismaximiliano@gmail.com', 'maxterom@gmail.com'];
      }
      function esAdmin() {
        return miMail() in ['manucontreras3@gmail.com', 'colanskymica@gmail.com', 'agustinan.contacto@gmail.com'];
      }
      allow read: if esEquipo();
      // Solo el documento "equipo" y solo el campo "topes".
      allow create, update: if esAdmin() && doc == 'equipo'
        && request.resource.data.keys().hasOnly(['topes'])
        && request.resource.data.topes is map;
    }
```

Sin esta regla la app funciona igual con los topes de siempre (5, y 6 para Mica y Agustina), pero
en Equipo y carga aparece el aviso de que falta la regla y no se pueden cambiar con − y +.

Cómo probar que quedó bien: entrar a Marcebra, abrir una tarea y mandar un comentario. Si aparece
"Los comentarios todavía no están activados" o "No tenés permiso para comentar", la regla no se publicó.

## Fase 5 — Pauta

No hace falta regla nueva: la conclusión se guarda adentro de cada campaña (`campanias`), que ya
tiene su regla.

## Fase 7 — `reuniones`

Mismo lugar que los bloques anteriores: adentro de `match /databases/{database}/documents { … }`.
Solo Manu, Mica y Agustina leen, crean, editan y borran reuniones. Producción no las ve.

```
    match /reuniones/{id} {
      function esAdmin() {
        return request.auth != null && request.auth.token.email.lower() in
          ['manucontreras3@gmail.com', 'colanskymica@gmail.com', 'agustinan.contacto@gmail.com'];
      }
      allow read, write: if esAdmin();
    }
```

Sin esta regla, la sección Reuniones muestra el aviso "Firebase todavía no deja guardar reuniones"
y no deja cargar nada. El resto de la app sigue igual.

Cómo probar que quedó bien: entrar como Manu, Mica o Agustina, ir a **Reuniones**, tocar
**+ Reunión** y guardarla. Si aparece "No tenés permiso para guardar esto", la regla no se publicó.

## Mejoras dic 2026 — `tablero` y `checkins`

Mismo lugar que los bloques anteriores: adentro de `match /databases/{database}/documents { … }`.
Son dos bloques; pegá los dos.

- **`tablero`**: kit de cada marca, objetivo de la semana y bandeja de pedidos que entran.
  Todo el equipo lo lee; solo Manu, Mica y Agustina lo cambian.
- **`checkins`**: las preguntas del lunes y del viernes. Todo el equipo lee; cada uno escribe solo su respuesta.

```
    match /tablero/{id} {
      function miMail() { return request.auth == null ? '' : request.auth.token.email.lower(); }
      function esEquipo() {
        return miMail() in ['manucontreras3@gmail.com', 'colanskymica@gmail.com', 'agustinan.contacto@gmail.com',
          'luchixo34@gmail.com', 'salvacontre.c@gmail.com', 'bishelsalexismaximiliano@gmail.com', 'maxterom@gmail.com'];
      }
      function esAdmin() {
        return miMail() in ['manucontreras3@gmail.com', 'colanskymica@gmail.com', 'agustinan.contacto@gmail.com'];
      }
      allow read: if esEquipo();
      allow write: if esAdmin();
    }

    match /checkins/{id} {
      function miId() {
        return request.auth == null ? '' : {
          'manucontreras3@gmail.com': 'manu',
          'colanskymica@gmail.com': 'mica',
          'agustinan.contacto@gmail.com': 'agus',
          'luchixo34@gmail.com': 'luciano',
          'salvacontre.c@gmail.com': 'salva',
          'bishelsalexismaximiliano@gmail.com': 'maxi',
          'maxterom@gmail.com': 'santi'
        }.get(request.auth.token.email.lower(), '');
      }
      allow read: if miId() != '';
      // Cada uno guarda solo su respuesta: el id es semana-tipo-persona.
      allow create, update: if miId() != ''
        && request.resource.data.de == miId()
        && id == request.resource.data.semana + '-' + request.resource.data.tipo + '-' + miId();
      allow delete: if miId() in ['manu', 'mica', 'agus'];
    }
```

Sin estas reglas Marcebra anda igual: la bandeja, el objetivo y la pregunta del lunes/viernes no aparecen,
y en **Marcas** y **Equipo y carga → Preguntas** sale el aviso de que falta la regla.

El paquete por fiesta, la entrega automática, los tiempos por estado, las versiones, la carga por semana,
la vista Feed y el cronómetro **no necesitan regla nueva**: se guardan adentro de cada tarea.

Cómo probar que quedó bien: entrar como Mica o Agustina, ir a **Marcas**, tocar **Cargar kit** en una marca y
guardar. Si aparece "Falta la regla de Firebase para guardar esto", la regla no se publicó.

## Anotaciones de cumplimiento — `notas`

Mismo lugar que los bloques anteriores: adentro de `match /databases/{database}/documents { … }`.
Respeta lo que ya hace la app:

- **Manu** lee, crea, cambia y borra todas.
- **Mica y Agustina** solo ven las que no son privadas (no ven las que hablan de ellas). Pueden anotar
  sobre producción y freelancers, y cambiar o borrar solo las que escribieron ellas.
- **Producción** no ve ninguna.
- Una anotación sobre Mica o Agus queda marcada como privada sí o sí: nadie puede guardarla como pública.

```
    match /notas/{id} {
      function miId() {
        return request.auth == null ? '' : {
          'manucontreras3@gmail.com': 'manu',
          'colanskymica@gmail.com': 'mica',
          'agustinan.contacto@gmail.com': 'agus',
          'luchixo34@gmail.com': 'luciano',
          'salvacontre.c@gmail.com': 'salva',
          'bishelsalexismaximiliano@gmail.com': 'maxi',
          'maxterom@gmail.com': 'santi'
        }.get(request.auth.token.email.lower(), '');
      }
      function esJefe() { return miId() == 'manu'; }
      function esAdmin() { return miId() in ['manu', 'mica', 'agus']; }
      // "privada" tiene que decir la verdad: true si la anotación es sobre Mica o Agus.
      function privadaOk(d) { return d.privada == (d.sobre in ['mica', 'agus']); }
      // Mica y Agus solo pueden escribir anotaciones públicas (o sea, no sobre ellas).
      function puedeEscribir(d) { return privadaOk(d) && (esJefe() || d.privada == false); }

      // Leer: Manu todas; Mica y Agus solo las no privadas (la app ya pide solo esas).
      allow read: if esJefe() || (esAdmin() && resource.data.privada == false);
      // Crear: a nombre propio.
      allow create: if esAdmin()
        && request.resource.data.autor == miId()
        && puedeEscribir(request.resource.data);
      // Cambiar: Manu cualquiera; Mica y Agus las suyas. El autor no cambia.
      allow update: if esAdmin()
        && (esJefe() || resource.data.autor == miId())
        && request.resource.data.autor == resource.data.autor
        && puedeEscribir(request.resource.data);
      // Borrar: Manu cualquiera; Mica y Agus las suyas.
      allow delete: if esJefe() || (esAdmin() && resource.data.autor == miId());
    }
```

Sin esta regla el balance anda igual, pero en **Equipo y carga → Balance** sale el aviso
"Firebase todavía no deja guardar anotaciones" y no aparecen los botones de anotar.

Cómo probar que quedó bien:
1. Entrar como Manu, ir a **Equipo y carga → Balance**, tocar **+ Anotación** sobre alguien de producción y guardar.
   Recargar la página: tiene que seguir ahí.
2. Anotar sobre Mica: el aviso dice "Solo la ves vos". Entrar con la cuenta de Mica (o pedirle que mire):
   esa no le aparece, la de producción sí.
3. Si aparece "No tenés permiso para guardar esto", la regla no se publicó.

## Novedades leídas — `leidos`

Mismo lugar que los bloques anteriores: adentro de `match /databases/{database}/documents { … }`.
Un documento por persona (el id es el de la persona: `manu`, `luciano`…) con `hasta` (todo leído hasta ese
momento) y `sueltos` (avisos leídos de a uno). Cada uno lee y escribe solo el suyo; nadie lo borra.

```
    match /leidos/{id} {
      function miId() {
        return request.auth == null ? '' : {
          'manucontreras3@gmail.com': 'manu',
          'colanskymica@gmail.com': 'mica',
          'agustinan.contacto@gmail.com': 'agus',
          'luchixo34@gmail.com': 'luciano',
          'salvacontre.c@gmail.com': 'salva',
          'bishelsalexismaximiliano@gmail.com': 'maxi',
          'maxterom@gmail.com': 'santi'
        }.get(request.auth.token.email.lower(), '');
      }
      allow read: if miId() != '' && miId() == id;
      allow create, update: if miId() != '' && miId() == id
        && request.resource.data.keys().hasOnly(['hasta', 'sueltos'])
        && request.resource.data.hasta is number
        && (!('sueltos' in request.resource.data)
            || (request.resource.data.sueltos is list && request.resource.data.sueltos.size() <= 100));
    }
```

Sin esta regla Marcebra anda igual: lo leído queda guardado en cada dispositivo, como antes (no se sincroniza
entre celu y compu).

Cómo probar que quedó bien: abrir Marcebra en la compu y en el celu con la misma cuenta. En la compu, ir a
**Novedades** y tocar **Marcar todo como leído**. En el celu, el número rojo de Novedades tiene que desaparecer
solo, sin recargar.
