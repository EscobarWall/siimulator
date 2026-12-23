# Siimulator

**El SII simulado para probar tu propio software de facturación electrónica de Chile**, antes de tener certificado digital de un PSC, CAF reales o acceso al ambiente de certificación del SII.

- **URL:** `https://siimulator.powerbeetech.cl`
- **Documentación:** [developers.powerbeetech.cl/siimulator/](https://developers.powerbeetech.cl/siimulator/) y [Protocolo del SII](https://developers.powerbeetech.cl/protocolo-sii/)
- **Kits de prueba** (certificado y CAF por RUT): [Casos de prueba](https://developers.powerbeetech.cl/casos/)
- **Costo:** ninguno. Sin registro.

> **No ingreses datos reales.** Es un servicio compartido y anónimo: lo que envías vive en memoria hasta 24 horas y luego se borra, y otros desarrolladores usan la misma instancia. Usa solo los RUT, certificados y CAF del kit.

El Siimulator responde **como el SII**: las mismas rutas, los mismos formatos y los mismos estados. No reemplaza la certificación real ante el SII ni la garantiza.

![Tu core usa las mismas rutas del SII; para probar apunta a siimulator.powerbeetech.cl con el certificado y los CAF del kit, y para certificar, a los hosts del SII](assets/como-funciona.svg)

## Empezar

1. Comprueba que llegas al servicio: pide una semilla, sin clave ni registro.

   ```bash
   curl https://siimulator.powerbeetech.cl/recursos/v1/boleta.electronica.semilla
   ```

   Responde un XML con `ESTADO` `00` y la `SEMILLA`.
2. Descarga el kit de `22222222-2` (`DEMO_ACEPTA`) desde [Casos de prueba](https://developers.powerbeetech.cl/casos/): trae el certificado y los CAF.
3. Cambia el host del SII por `siimulator.powerbeetech.cl` en tu core y sigue estos pasos:

![Cinco pasos: pedir la semilla, firmarla en tu equipo, canjearla por un token, enviar el sobre y consultar el estado con el track ID hasta que sea final](assets/flujo.svg)

El código de la semilla, la firma, el token y la consulta de estado está en Node.js, Python y C# en el [Protocolo del SII](https://developers.powerbeetech.cl/protocolo-sii/). El armado, el timbre y la firma del sobre los hace tu core.

### Un ejemplo

![Ejemplo con una factura: CrSeed y GetTokenFromSeed responden ESTADO 00, DTEUpload responde STATUS 0 con un TRACKID y QueryEstUp responde EPR con un documento aceptado](assets/ejemplo.svg)

La semilla se usa una sola vez: si la canjeas de nuevo, responde `ESTADO` `-3`, «NO Existe SEED».

## Cambian los hosts, no las rutas

| Uso | SII (certificación) | Siimulator |
|---|---|---|
| Semilla y token de factura (SOAP) | `maullin.sii.cl/DTEWS/CrSeed.jws`, `…/GetTokenFromSeed.jws` | `siimulator.powerbeetech.cl/DTEWS/CrSeed.jws`, `…/GetTokenFromSeed.jws` |
| Envío de factura (upload) | `maullin.sii.cl/cgi_dte/UPL/DTEUpload` | `siimulator.powerbeetech.cl/cgi_dte/UPL/DTEUpload` |
| Estado del envío y del documento (SOAP) | `maullin.sii.cl/DTEWS/QueryEstUp.jws`, `…/QueryEstDte.jws` | `siimulator.powerbeetech.cl/DTEWS/QueryEstUp.jws`, `…/QueryEstDte.jws` |
| Semilla, token, envío y estado de boleta (REST) | `apicert.sii.cl/recursos/v1/…`, `pangal.sii.cl/recursos/v1/…` | las mismas rutas bajo `siimulator.powerbeetech.cl` |
| Registro de aceptación o reclamo | `ws2.sii.cl/WSREGISTRORECLAMODTECERT/…` | `siimulator.powerbeetech.cl/WSREGISTRORECLAMODTE/…` |

La tabla completa, con producción, está en la [documentación](https://developers.powerbeetech.cl/siimulator/).

## Qué valida

Como el SII: la firma de la semilla, el esquema (XSD) y la firma del sobre y de cada DTE, el timbre (`FRMT` del documento y `FRMA` del CAF), los montos y que el RUT del envío coincida con el del certificado y el de la carátula. Responde con los mismos estados y códigos (`EPR`, `RSC`, `RFR`, `RCT`, `RCH`, `LOK`…). Un rechazo se indica pero no se explica cuando el SII tampoco lo explica.

![Al enviar una factura se revisa el esquema (STATUS 7 si falla), la firma (STATUS 8), la carátula (RCT) y el timbre y los montos (documento rechazado); si todo está bien, el envío queda EPR](assets/validaciones.svg)

## RUT de prueba

Cada RUT del catálogo tiene un comportamiento conocido, para provocar cada respuesta del SII sin configurar nada:

| RUT | Código | Comportamiento |
|---|---|---|
| `22222222-2` | `DEMO_ACEPTA` | Acepta todo envío y documento (admite los marcadores `[SIM:RECHAZAR]` y `[SIM:REPAROS]`). |
| `33333333-3` | `DEMO_SIN_FOLIOS` | Kit sin CAF: para probar la falta de folios en tu core. |
| `44444444-4` | `DEMO_REPAROS` | Cada documento queda aceptado con reparos. |
| `55555555-5` | `DEMO_RECHAZA_DTE` | Recibe el sobre y rechaza cada documento. |
| `66666666-6` | `DEMO_RECHAZA_ENVIO` | Rechaza el sobre entero (`RSC`). |
| `77777777-7` | `DEMO_LENTO` | Tres consultas en proceso antes del estado final. |
| `88888888-8` | `DEMO_SII_CAIDO` | Responde 5xx al envío. |

El kit de cada RUT trae un certificado autofirmado (`.pfx` con su contraseña) y CAF de los tipos 33, 34, 39, 41, 52, 56 y 61 firmados por la llave del «SII» del Siimulator, más la parte pública de esa llave. Descárgalo desde [Casos de prueba](https://developers.powerbeetech.cl/casos/).

## Con un asistente de IA

El [servidor MCP de PowerBee DTE](https://developers.powerbeetech.cl/integracion-ia/) (`https://mcp.powerbeetech.cl/`) permite que Claude Code, Cursor o VS Code pidan semillas y tokens al Siimulator, envíen tus sobres ya firmados y expliquen cada estado. La firma la haces siempre tú, en tu equipo.

## Límites

Es un servicio compartido con límites por minuto y por IP. Si recibes `429`, espera antes de reintentar.

## Reportar un problema

Abre un *issue* en este repositorio con la ruta llamada, la respuesta recibida y el RUT de prueba usado. **No adjuntes certificados, llaves ni datos reales.**
