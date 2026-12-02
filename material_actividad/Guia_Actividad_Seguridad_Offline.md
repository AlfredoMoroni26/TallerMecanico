# Material para la actividad sin Internet

Este material permite explicar Swagger, clickjacking y caducidad de tokens desde la laptop, sin depender de la red de la escuela.

## Qué llevar

1. La carpeta completa `C:\TallerMecanico` en la laptop o USB.
2. Los videos y miniaturas que están en `C:\TallerMecanico\presentaciones\miniaturas`.
3. La base local `backend\taller_mecanico.db` solamente si se necesita demostrar datos ya registrados. Es información local: no debe compartirse públicamente.
4. Los archivos locales `.env` solo en la laptop de trabajo; no se suben a GitHub, nube ni USB público porque contienen configuración sensible.

## Comprobación antes de salir

Desde `backend`, inicia la API:

```powershell
.\.venv\Scripts\Activate.ps1
uvicorn app.main:app --reload
```

En otra terminal, desde `frontend`, inicia la interfaz:

```powershell
npm run dev
```

Abre estas direcciones antes de desconectarte para confirmar que funcionan localmente:

- Aplicación: `http://127.0.0.1:5173`
- Swagger: `http://127.0.0.1:8000/docs`
- Estado de API: `http://127.0.0.1:8000/health`

Las dependencias ya instaladas en `backend\.venv` y `frontend\node_modules` permiten arrancar sin descargar paquetes. Los archivos de Swagger también están guardados en `backend\app\static\swagger`, por lo que `/docs` no necesita Internet.

## Qué mostrar en Swagger

1. Abre `/docs` y explica que Swagger muestra los endpoints, parámetros, respuestas y contratos de la API.
2. Inicia sesión mediante `POST /api/v1/auth/login` solo en un entorno propio.
3. Copia el token de acceso de forma privada y usa **Authorize** con `Bearer` para probar un endpoint protegido como `GET /api/v1/users/me`.
4. Cierra sesión y no grabes ni compartas el token.

## Clickjacking

Clickjacking ocurre cuando un sitio malicioso incrusta una aplicación dentro de un iframe para engañar al usuario y lograr clics no deseados.

La mitigación implementada usa estas cabeceras:

- `X-Frame-Options: DENY`
- `Content-Security-Policy: frame-ancestors 'none'`

Con ellas, el navegador bloquea que la aplicación se muestre dentro de un iframe, incluso si el sitio externo intenta cargarla.

## Caducidad de tokens

- El token de acceso dura 15 minutos.
- El token de renovación dura 7 días y se puede revocar al cerrar sesión.
- El backend verifica la fecha de expiración (`exp`) y rechaza tokens caducados con respuesta `401`.

En Burp Suite, bajo autorización y sobre la instancia local, basta revisar la respuesta de inicio de sesión, confirmar la cabecera de autorización y verificar que un token vencido no sea aceptado. No intentes probar servicios ajenos.
