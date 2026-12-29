# JARVIS

## Chat con Gemini

1. Configura `GEMINI_API_KEY` en el archivo `.env` de la raíz con una clave de Google AI Studio. No uses el prefijo `VITE_` para la clave.
2. Opcionalmente, configura `GEMINI_MODEL` con un modelo disponible para tu clave. El valor predeterminado es `gemini-3.5-flash-lite`.
3. Ejecuta `npm run dev`, abre la dirección indicada por Vite y envía un mensaje desde el chat. Reinicia Vite cuando cambies la configuración.


El navegador envía la conversación a `/api/gemini`; el servidor conserva la clave y llama a Gemini. El historial se mantiene mientras el chat esté abierto y se reinicia al seleccionar «Nuevo chat» o recargar la página. En Vercel, configura las mismas variables de entorno para el servidor y vuelve a desplegar.

Para conversar por voz, pulsa «Activar voz», permite el acceso al micrófono y habla. El navegador transcribe y envía el mensaje; la respuesta se lee en voz alta. Usa «Hablar» para el siguiente mensaje y «Desactivar voz» para detener la función. Requiere un navegador compatible, como Chrome o Edge, y HTTPS o localhost. Según el navegador, el reconocimiento puede enviar el audio a un servicio externo.

Si una respuesta no se reproduce automáticamente o quieres volver a escucharla, usa el botón «Escuchar» debajo de ella. Comprueba también el volumen, la salida de audio y que la pestaña no esté silenciada.

La lógica de Gemini está en `src/main/services/gemini/route.ts`; `api/gemini.ts` la expone en Vercel y el middleware de Vite la expone durante el desarrollo local.

Edita `src/main/services/gemini/system-instruction.md` para cambiar las instrucciones del asistente. Los cambios se leen en cada solicitud local; en Vercel debes volver a desplegar. No incluyas credenciales ni datos sensibles en el archivo.

Para probar la carga de instrucciones sin consumir la API, ejecuta `node --test src/main/services/gemini/instruction.test.mjs`.
