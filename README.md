# Mis impuestos

Aplicación personal para registrar vencimientos y pagos. Los datos se guardan en el almacenamiento local del navegador; no se incluyen en este repositorio.

## Uso local

Abrí `index.html` en un navegador. Para usar autenticación de Google/Firebase, serví la carpeta en `http://localhost:8000` y agregá `localhost` a los dominios autorizados de Firebase:

```powershell
py -m http.server 8000
```

Después abrí `http://localhost:8000`.

## Sincronización

La sincronización automática con Firebase todavía requiere registrar una aplicación web en el proyecto, habilitar Google Authentication y configurar Firestore con reglas que limiten el acceso al usuario autenticado. Hasta completar esa configuración, se puede usar el almacenamiento local y la copia manual de datos.

No agregues claves privadas ni archivos de cuenta de servicio a este repositorio.
