# oveja-auth-callback

Página estática (GitHub Pages) que recibe la redirección del inicio de sesión unificado de Meta para la app del agente de Instagram de Oveja Patagónica.

- URL: https://oveja-patagonica.github.io/oveja-auth-callback/
- Muestra el `code` que devuelve Meta para canjearlo por el token desde el servidor. No guarda ni envía nada, y saca el código de la barra de direcciones.
- El código sirve una sola vez y vence en pocos minutos. Canjearlo necesita la clave secreta de la app, que nunca va en este repositorio.
- Decisión: ADR-008 en la documentación del proyecto.
