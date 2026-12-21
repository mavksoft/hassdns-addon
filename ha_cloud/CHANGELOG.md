# Changelog

## 1.6.2

- Se retira el envío de avisos de 404 a la telemetría central: desde la instancia de Home Assistant nunca se aceptaban y llevaba una clave en el código.

## 1.6.1
- «Volver a Home Assistant»: tras guardar vuelve a la ficha del add-on derivando el slug real de la ruta de HA (antes se quedaba en el panel con history.back). Fallback a history.back si no se puede.

## 1.6.0
- Idioma automático: el panel se muestra en el idioma del usuario de Home Assistant (en/es/de/fr/it/pt, detectado por Accept-Language).
- Un solo botón «Volver» (se quitó el duplicado).
- Al «Guardar selección»: página de confirmación «✓ Configuración guardada» con retorno automático a Home Assistant.

## 1.5.1
- POST→Redirect→GET en login/selección/logout: ya no aparece el aviso «¿reenviar formulario?» al ir atrás.
- Logging del write-back (`[panel] …`) para diagnosticar si el Supervisor rechaza la escritura de opciones.

## 1.5.0
- El login escribe la selección en las OPCIONES del add-on (pestaña Configuración) vía Supervisor API y reinicia para aplicarlas — antes solo se guardaba en /data y la Configuración quedaba vacía.
- config.yaml: `hassio_api` + rol `manager` (para escribir self-options), `token` opcional.
- run.sh: arranca el panel siempre (sin dominios no aborta: se puede entrar a hacer login); IP enrutada por proveedor (propio/DuckDNS).

## 1.4.2
- Fix CSS: `label{flex-direction:column}` del rediseño apilaba las filas de subdominios — `.dom-row` ahora fuerza `flex-direction:row`.


## 1.4.1
- Panel: checkboxes para elegir qué subdominios se sincronizan (guarda `selected` en /data; run.sh filtra por ella; guardar sin marcas reactiva todos). La pestaña Configuración sigue como fallback manual.



## 1.4.0
- Formularios del panel con rutas realmente relativas (action=login/register/logout sin barra) — la 1.3.5 no llegó a las acciones por el markup nuevo → 404 real en login/registro. Versión restablecida sobre la línea 1.3.x.
## 1.3.9
- Fix navegación: el botón «Volver a Home Assistant» usa de nuevo el retroceso en historial (history.back en parent/top), evitando errores 404 al navegar fuera del contexto Ingress.

## 1.3.8
- Logo e icono: fondo 100% transparente en logo.png e icon.png (sin caja negra cuadrada), y texto «Hass» en gris oscuro pizarra (#0f172a) + «DNS» en cian (#0284c7) para contraste y legibilidad perfecta sobre la tarjeta blanca de Home Assistant sin recortes de texto.

## 1.3.7
- Logo: nuevo banner con contenedor cápsula oscuro y borde cian, con texto «HassDNS» completo y legible tanto en modo claro como oscuro de Home Assistant.
- Navegación: el botón «Volver a la ficha del add-on» redirige directamente a la vista de información y controles del complemento (`/hassio/addon/ha_cloud/info`).

## 1.3.6
- Fix CSS: estilo global para inputs (sin depender de type=text explícito), altura uniforme de 44px y control de autofill de llaveros/navegadores para mantener el tema oscuro.

## 1.3.5
- Rediseño completo de la interfaz ingress: paridad visual con hassdns.com (fondo sutil de red y domótica, tarjeta centrada en ambos ejes con glassmorphism, tipografía General Sans).
- Botón «Volver a Home Assistant» en la cabecera y tarjeta para retroceder y salir del panel sin quedar atrapado en la vista Ingress.

## 1.3.4
- Dockerfile: copia /panel + apk python3 (la UI daba 502 Bad Gateway — app.py no existia en la imagen).

## 1.3.3
- duckdns_token traducido en los 6 idiomas (aparecía crudo sin traducción).

## 1.3.2
- DOCS/README actualizados al flujo login/register del panel.

## 1.3.1
- Registro de cuenta embebido en el panel (api_register.php + auto-login).

## 1.3.0
- Panel propio por ingress (login usuario+pass → api_token+dominios a /data, password nunca persiste, config 600) + run.sh usa la config del panel como override.

## 1.2.0
- Nombres de cert únicos por defecto (`hassdns_fullchain.pem`/`hassdns_privkey.pem`) — sin colisión con otros add-ons.
- Multi-proveedor DNS-01: dominios `*.duckdns.org` enrutan a la API de DuckDNS (`duckdns_token`) — un cert con SANs cruzados.
- `map: ssl:rw` — /ssl escribible.

## 1.1.0
- Rebranding a HassDNS (hassdns.com como marca principal).
- Multi-zona: acepta dominios hassdns.com y ha-cloud.es; endpoint canónico hassdns.com (zona-agnóstico, envía el FQDN completo).

## 1.0.0
- Primera versión: update de IP + certificado Let's Encrypt por DNS-01.

## 1.3.5
- Panel: rutas relativas (action=login/logout/register, refresh url=.) — bajo ingress las absolutas iban a la raíz del dominio → 404.
