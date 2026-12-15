# Integral Motor — notas para Claude

App de una rectificadora (presupuestos, órdenes, pagos/caja, cheques, clientes, proveedores, stock, precios). Usuario: habla en español rioplatense (voseo); respuestas cortas, sin tecnicismos.

## Dónde vive cada cosa
- **App real**: `index.html` de este repo, publicado con GitHub Pages en https://integralmotor.github.io/integral-motor/ (rama `main`, carpeta raíz, `.nojekyll`).
- **Datos reales**: Firebase, proyecto `integral-motor` (Firestore + login con Google). Mismas colecciones que antes: `presupuestos`, `clientes`, `salidas`, `proveedores`, `stock`, `stockmov`, `egresos`, `config/precios`, `config/contador`, `config/lock_num`; usuarios en `config/usuarios {emails:[], uids:[], perm:[{m, uid?, p:[...]}]}`: `emails` = cuentas de Google habilitadas; `uids` = usuarios con contraseña (se guardan como `usuario@integralmotor.local`); `perm` = permisos por usuario (`todo`, `pres`, `ord`, `cli`, `cob`; sin entrada = Todo). El administrador entra solo con Google. Los arrays anidados se guardan como `{_a_:[...]}` (Firestore no los acepta); el adaptador `fbEnc/fbDec` de la app lo resuelve solo.
- **Versión de prueba**: el artifact de Claude https://claude.ai/artifact/2KBh1YBBxHYJ52hhdPuBCs. Es el MISMO código; dentro de Claude usa la base del artifact (copia vieja de los datos) y muestra el cartel "VERSIÓN DE PRUEBA".
- `firestore.rules`: copia de las reglas cargadas en la consola de Firebase. Los mails de administrador (uno o varios, separados por coma) están en dos lugares: `tools/firebase.json` (→ `FB_ADMIN`) y las reglas en la consola (los cambia el usuario).

## Cómo trabajamos (acordado con el usuario)
1. Cada cambio se hace primero en el artifact de Claude (leerlo con la acción `read`, editar, probar, publicar ahí) y se le muestra al usuario.
2. **Solo cuando el usuario dice "publicalo"** se actualiza la app real:
   `python3 tools/build_web.py <archivo del artifact>` → commit (`index.html` y `version.json`) → push a `main`.
   `build_web.py` pone un número de versión nuevo en la app (`APPV`) y en `version.json`; la app abierta lo revisa cada 5 minutos y al volver a primer plano, y si cambió muestra arriba el aviso "Nueva versión · Actualizar" (recarga sin cerrar la app).
3. Si GitHub Pages no se actualiza, empujar un commit vacío (`git commit --allow-empty`).
4. Si se cambia `sw.js`, subir el nombre del caché (`im-v1` → `im-v2`).

## Detalles del código
- Fuera de Claude, `window.claude` no existe: la app crea uno propio (`window.claude.use('db')` → Firebase con login; `use('downloads')` → descarga normal). No cambiar la forma en que el resto de la app usa `db`.
- La pantalla "Configuración" (antes Respaldo, `tab=='bk'`) tiene los respaldos y, fuera de Claude: Tu cuenta (cambiar contraseña), Usuarios y permisos (solo admin) e Importar datos.
- Los permisos se aplican en la app (oculta/desactiva botones con `pmGate` y secciones con `tabOk`); las reglas de Firestore solo controlan quién entra.
- Carpeta para los PDF (Configuración, solo computadora con Chrome/Edge): `pdPick` elige la carpeta con `showDirectoryPicker`, se guarda en IndexedDB (`im-carpeta`), y `bajar()` escribe ahí los .pdf. (El usuario no quiere botón de Drive en el celu.)
- Modo "Solo ver y enviar" (permiso `env`, exclusivo como `todo`; el usuario NO quiere que cobre): `svOn()` → la app muestra solo `svList` (buscar) y `svDet` (ver/enviar presupuesto, estado de cuenta, estado general y tarjeta de service). Se engancha envolviendo `render`, `vw`, `edT` y `talRO`. El admin lo prueba con "Ver cómo se ve" en Configuración (`svTry`, `SVP`). En el CELU, quien tiene Todo (el admin) también abre en la pantalla simple (`svMe`, se recuerda en localStorage `K+'svMe'`); "☰ App completa" (`svFull`) pasa a la app de siempre y en Inicio aparece la barra "Volver a simple" (`svSimple`). Cada fila de la lista tiene "📄 Ver" (`verPdfQ`) y "Enviar" (`svWaQ`, arma el PDF sin salir de la lista). En las pruebas de celu poner `localStorage K+'svMe'='0'` para ver la app completa.
- Contraseñas de usuarios: se guardan en `config/claves {L:[{m,p}]}` (solo el admin la lee/escribe según las reglas). Se guardan al crear/recuperar un usuario (`usrNewPw`/`usrRec`) o el admin la escribe y la app la comprueba entrando con la app secundaria 'alta' (`clvChk`). En Usuarios y permisos: "👁 Ver" (`clvH`). Un nombre quitado se recupera con la contraseña anterior (`usrRec`).
- Imprimir: `imprimir(k)` arma las hojas con CanvasDoc en alta resolución y llama a `window.print()`; si el dispositivo no abre la impresión (p. ej. dentro de Claude), descarga un PDF para imprimir.

## Pendientes para subir después (el usuario dijo "apuntá para subir después")
- **Carga simple de cheques** (aprobada en fotos, falta armarla en la prueba): botones de bancos Nación, Galicia, Santander, BBVA, Macro, Supervielle, Credicoop, Patagonia, ICBC + "🔍 Otro…" (busca y guarda; los más usados van primero; recuerda el banco del último cheque del cliente). N° de cheque. **Fecha de cobro = la que figura en el cheque** (calendario, arranca vacía, sin botones de días; muestra "Faltan N días"). **Tipo a la vista** (Común / Pago diferido / E-cheq; se marca solo según la fecha). Titular opcional: "👤 El cliente" (completa nombre y CUIT de la ficha) / "✏️ Otra persona" (+ titulares usados antes con ese cliente) / "No sé". CUIT opcional con guiones automáticos mientras se tipea (`fCuit`) y acceso a la consulta de cheques rechazados del BCRA. "Más datos" cerrado: emisión, cruzado, endoso, observaciones. En PC dos columnas (cheque | titular). Si se registra sin fecha: cartel "Falta la fecha de cobro" con "📅 Cargar la fecha" / "Registrar igual". Bancos escritos en "Otro…" se corrigen solos (mayúsculas, siglas BBVA/ICBC/BICE, "bco"→"Banco", reconoce los ya existentes aunque estén mal escritos).
- **Tarjeta del cheque ordenada** en Cheques → Recibidos: arriba "Banco · N°", y renglones 👤 Titular / 🧾 Lo entregó (cliente y N° de cliente) / 📅 Se cobra (fecha · tipo).
