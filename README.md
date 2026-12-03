# Mis impuestos

Aplicación personal para registrar vencimientos y pagos. Guarda los datos en el navegador y, al iniciar sesión con Google, sincroniza impuestos, pagos y nombres de casas con Firestore en tu cuenta. Cada usuario solo puede acceder a su propio documento.

## Uso local

En la carpeta del proyecto, iniciá un servidor local:

```powershell
py -m http.server 8000
```

Abrí `http://localhost:8000`. La autenticación de Google requiere servir la página por HTTP y no funciona al abrir `index.html` directamente como archivo.

## Instalar la app

La app también está publicada en [GitHub Pages](https://hectorallotecnica3mdp.github.io/mis-impuestos/) y se puede instalar desde el navegador: en Android, elegí **Instalar app** o **Agregar a pantalla principal** en el menú de Chrome; en iPhone/iPad, usá **Compartir → Agregar a pantalla de inicio** en Safari; en escritorio, usá el ícono **Instalar** de la barra de direcciones si aparece. El sitio necesita conexión para sincronizar; la app shell y los datos guardados localmente quedan disponibles sin conexión después de la primera visita.

## Configuración de Firebase

La app ya incluye la configuración pública del SDK web del proyecto `impuestos-5a470`. En Firebase Console:

1. En **Authentication → Sign-in method**, habilitá el proveedor **Google** y elegí un correo de soporte.
2. En **Authentication → Settings → Authorized domains**, agregá `localhost` para uso local y `hectorallotecnica3mdp.github.io` para GitHub Pages.
3. En **Firestore Database**, crea la base de datos. En **Rules**, publica el contenido de [`firestore.rules`](firestore.rules), que limita la lectura y escritura a la cuenta autenticada propietaria del documento.

La app guarda el estado sincronizado en `users/{uid}`. Al iniciar sesión, los datos existentes en Firestore reemplazan el estado local; si el documento todavía no existe, la app migra los datos locales de ese navegador. Sin sesión o conexión, el almacenamiento local y la importación/exportación manual siguen disponibles.

La configuración del SDK web (incluida la API key del navegador) identifica la app, no es una credencial privada. Nunca agregues claves de cuentas de servicio ni credenciales privadas al repositorio.
