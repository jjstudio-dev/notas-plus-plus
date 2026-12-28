# Notas ++

**Notas, voz, proyectos y pequeño negocio en una sola app Android.** Funciona sin conexión y guarda tus datos cifrados en el móvil, sin cuenta ni registro.

**[⬇ Descargar el APK](https://github.com/jjstudio-dev/notas-plus-plus/releases/latest)** · Versión 1.2.0 · En español

<p align="center">
  <img src="fotos/inicio.png" width="24%" alt="Pantalla de inicio con el resumen de notas, proyectos y pedidos">
  <img src="fotos/notas.png" width="24%" alt="Lista de notas">
  <img src="fotos/proyecto.png" width="24%" alt="Tablero de un proyecto con sus tareas">
  <img src="fotos/pedido.png" width="24%" alt="Presupuesto con sus líneas y totales">
</p>

## Qué puedes hacer

- **Notas:** formato Markdown con vista previa, carpetas, etiquetas, favoritas, adjuntos, búsqueda y papelera.
- **Voz:** graba también con la pantalla apagada, escribe la transcripción y conviértela en nota.
- **Proyectos:** tableros con tareas, prioridades, fechas y listas de comprobación.
- **Agenda:** avisos, tareas y pedidos en lista o en calendario mensual.
- **Presupuestos y pedidos:** líneas con IVA, entregas y cobros parciales, y seguimiento hasta el cobro.
- **Compras, productos y reventa:** existencias por lotes, costes y beneficio real.
- **Asistente de IA (opcional):** lee facturas y responde sobre tus datos con el proveedor y la clave que tú configures.

<p align="center">
  <img src="fotos/editor.png" width="24%" alt="Vista previa de una nota">
  <img src="fotos/calendario.png" width="24%" alt="Calendario mensual">
  <img src="fotos/voz.png" width="24%" alt="Grabación de una nota de voz">
  <img src="fotos/claro.png" width="24%" alt="Ajustes con el tema claro">
</p>

## Instalación

1. Abre [Releases](https://github.com/jjstudio-dev/notas-plus-plus/releases/latest) desde el móvil.
2. Descarga el APK que termina en `arm64-v8a`, válido para casi todos los móviles actuales. Si el tuyo es antiguo y no lo admite, usa el que termina en `armeabi-v7a`.
3. Abre el archivo y, si Android lo pide, permite instalar aplicaciones desde esa fuente.

Necesitas **Android 7.0 o posterior**. Junto a cada APK hay un archivo `.sha256` para comprobar que la descarga es correcta.

## Privacidad

- Los datos se guardan en tu móvil, en una base de datos cifrada.
- Puedes bloquear la app con huella, cara o PIN.
- Las copias de seguridad `.nexus` van cifradas con tu contraseña. **Si la pierdes, no se pueden recuperar.**
- Si activas la IA, lo que le envíes (por ejemplo, una factura) llega al proveedor que elijas. Sin configurarla, no se envía nada.

## Limitaciones actuales

- No hay transcripción automática: el texto de las grabaciones se escribe a mano.
- Las copias son manuales y no hay sincronización entre dispositivos.
- Los avisos no se pueden repetir y pueden retrasarse unos minutos.
- La sección «Servicios» aún no está disponible.

## Autoría y licencia

© 2026 **JJstudio** ([@jjstudio-dev](https://github.com/jjstudio-dev)). Se distribuye bajo la [Licencia No Comercial y Recíproca de Notas ++ 1.0](LICENSE.md). En resumen:

- **Puedes** usarla y compartirla gratis, sin fines comerciales y conservando la licencia y el aviso de [NOTICE](NOTICE).
- **Si compartes una versión modificada**, debes publicar su código con la misma licencia.
- **El uso comercial**, también para gestionar un negocio propio como autónomo, requiere autorización previa y por escrito. Solicítala abriendo una [*issue*](https://github.com/jjstudio-dev/notas-plus-plus/issues).

Este repositorio contiene la app compilada y su documentación; el código fuente no es público. Los componentes de terceros conservan sus licencias, que puedes ver en la app: Ajustes › Autoría y licencia › Componentes.
