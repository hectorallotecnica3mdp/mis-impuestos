# Mis impuestos

Aplicación personal para registrar vencimientos y pagos. Guarda los datos en el navegador y, al iniciar sesión con Google, sincroniza impuestos, pagos y nombres de casas con Firestore en tu cuenta. Cada usuario solo puede acceder a su propio documento.

## Uso local

En la carpeta del proyecto, iniciá un servidor local:

```powershell
py -m http.server 8000
```

Abrí `http://localhost:8000`. La autenticación de Google requiere servir la página por HTTP y no funciona al abrir `index.html` directamente como archivo.

## Configuración de Firebase

La app ya incluye la configuración pública del SDK web del proyecto `impuestos-5a470`. En Firebase Console:

1. En **Authentication → Sign-in method**, habilitá el proveedor **Google** y elegí un correo de soporte.
2. En **Authentication → Settings → Authorized domains**, agregá `localhost`.
3. En **Firestore Database**, crea la base de datos. En **Rules**, publica el contenido de [`firestore.rules`](firestore.rules), que limita la lectura y escritura a la cuenta autenticada propietaria del documento.

La app guarda el estado sincronizado en `users/{uid}`. Al iniciar sesión, los datos existentes en Firestore reemplazan el estado local; si el documento todavía no existe, la app migra los datos locales de ese navegador. Sin sesión o conexión, el almacenamiento local y la importación/exportación manual siguen disponibles.

La configuración del SDK web (incluida la API key del navegador) identifica la app, no es una credencial privada. Nunca agregues claves de cuentas de servicio ni credenciales privadas al repositorio.
