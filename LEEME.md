# Botellones: puesta en marcha

App web para el negocio de botellones de agua. No depende de Claude: la alojas gratis en GitHub Pages y los datos se guardan en Firebase (plan gratuito Spark, sin tarjeta). Ella la instala en el iPhone como una app y tú la abres en el PC; los dos ven los mismos datos.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa |
| `config.js` | Datos de tu proyecto de Firebase (lo llenas tú) |
| `firestore.rules` | Reglas de seguridad: solo ustedes dos pueden ver y escribir |
| `sw.js`, `manifest.webmanifest`, íconos | Para instalarla en el iPhone y que abra con mala señal |

Si `config.js` queda vacío, la app funciona igual pero guarda solo en ese teléfono, sin sincronizar.

## 1. Crear el proyecto de Firebase (10 minutos)

1. Entra a https://console.firebase.google.com con una cuenta de Google y crea un proyecto (por ejemplo `botellones`). Puedes desactivar Google Analytics.
2. **Firestore:** menú Compilación → Firestore Database → Crear base de datos. Elige **modo de producción** y una ubicación cercana (por ejemplo `southamerica-east1`, São Paulo).
3. **Inicio de sesión:** Compilación → Authentication → Comenzar → habilita **Correo electrónico/contraseña**.
4. En Authentication → Usuarios → **Agregar usuario**, crea dos cuentas: la de ella y la tuya, cada una con su correo y contraseña. Copia el **UID** de cada una (la columna "UID de usuario").

## 2. Poner las reglas de seguridad

1. Abre `firestore.rules` y reemplaza `UID_DE_ELLA` y `UID_TUYO` por los dos UID que copiaste.
2. En Firestore Database → pestaña **Reglas**, borra lo que hay, pega el contenido del archivo y toca **Publicar**.

Con esto nadie más puede leer ni escribir los datos, aunque tenga el enlace de la app.

## 3. Conectar la app con Firebase

1. En Firebase: ícono de engranaje → Configuración del proyecto → sección "Tus apps" → ícono web `</>` → registra la app (no hace falta Firebase Hosting).
2. Te muestra un bloque `firebaseConfig = { apiKey: ..., ... }`. Copia esos valores dentro de `config.js`.

Que `apiKey` esté a la vista en el archivo es normal en Firebase: lo que protege los datos son las reglas del paso 2.

## 4. Publicarla gratis en GitHub Pages

1. En GitHub crea un repositorio (por ejemplo `botellones`) y sube todos los archivos de esta carpeta a la raíz.
2. Settings → Pages → Source: **Deploy from a branch**, rama `main`, carpeta `/ (root)` → Save.
3. En uno o dos minutos queda en `https://TU-USUARIO.github.io/botellones/`.
4. En Firebase → Authentication → Configuración → **Dominios autorizados**, agrega `TU-USUARIO.github.io`.

Si no quieres usar GitHub, otra opción es arrastrar la carpeta a https://app.netlify.com/drop, que también es gratis.

## 5. Instalarla en el iPhone de ella

1. Abre el enlace en **Safari** (en Chrome no se puede instalar en iPhone).
2. Toca Compartir → **Agregar a pantalla de inicio**.
3. Ábrela desde el ícono e inicia sesión con su correo y contraseña. Solo hay que hacerlo una vez.

En el PC abres el mismo enlace e inicias sesión con tu cuenta.

## Uso diario

- Si se va la señal durante un domicilio, ella sigue registrando: arriba sale "Sin internet · se sube luego" y todo se sincroniza cuando vuelve la conexión.
- **Caja → Descargar Excel** baja un archivo con el resumen por día, ventas, clientes, gastos, abonos, inventario y arqueos.
- **Caja → Precios y respaldo** sirve para cambiar precios, costos de la embotelladora y la hora del aviso de arqueo, sacar una copia de seguridad y cerrar sesión.

## Si cambias algo del código

Cuando subas una versión nueva de `index.html`, cambia también `botellones-v1` por `botellones-v2` en la primera línea de código de `sw.js`. Así el iPhone toma la versión nueva.
