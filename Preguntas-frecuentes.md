# Preguntas frecuentes

---

## General

### Para que sirve este plugin?

CF Football Bypass automatiza el cambio entre modo Proxied (CDN) y DNS Only en Cloudflare cuando hay bloqueos masivos de IPs durante los partidos de futbol en Espana. Esto evita que sitios web legitimos pierdan trafico por los bloqueos judiciales indiscriminados.

### Es seguro usar este plugin?

Si. El plugin solo modifica el estado del proxy de Cloudflare (Proxied/DNS Only) en los registros que selecciones. No elimina ni modifica el contenido de los registros DNS. Si desactivas el plugin, restaura automaticamente el proxy (ON) en todos los registros seleccionados.

### Solo funciona con Cloudflare?

Si. El plugin esta disenado especificamente para trabajar con la API de Cloudflare. Tu DNS debe estar gestionado por Cloudflare.

### Que tipos de registros DNS soporta?

Registros **A**, **AAAA** y **CNAME**, que son los tipos mas comunes y los que se ven afectados por los bloqueos de IP.

---

## Configuracion

### Que tipo de autenticacion debo usar?

Recomendamos el **API Token de usuario** (Bearer). Es mas seguro que la Global API Key porque solo tiene los permisos minimos necesarios. Si necesitas un token que no dependa de un usuario concreto, usa el **API Token de cuenta**. Ver [Configuracion de Cloudflare](Configuracion-de-Cloudflare).

### Que permisos necesita el token?

Los permisos minimos son:
- **Zone: Read** - Para verificar el acceso a tu zona
- **DNS: Read** - Para listar los registros DNS
- **DNS: Edit** - Para cambiar el estado proxied/DNS Only

### Donde encuentro el Zone ID?

En el dashboard de Cloudflare, selecciona tu dominio, ve a la pagina de Vista general, y en la columna derecha busca la seccion API. Ahi esta el Zone ID.

### Donde encuentro el Account ID?

Lo necesitas solo si usas API Token de cuenta. Lo encuentras en:
- La URL del dashboard: `https://dash.cloudflare.com/ACCOUNT_ID`
- En la pagina de vista general de tu dominio, columna derecha, seccion API

### Para que sirve la IP de salida del servidor?

El plugin detecta la IP que tu servidor usa para comunicarse con la API de Cloudflare. Puedes usar esta IP para restringir tu API Token en Cloudflare, de forma que solo funcione desde tu servidor. Esto anade una capa extra de seguridad.

---

## Funcionamiento

### Que pasa si la deteccion de futbol falla?

Si hay un error al consultar hayahora.futbol, el plugin asume que **no hay futbol** por seguridad. Esto significa que no hara cambios y mantendra el estado actual. Es un enfoque conservador para evitar desactivar el proxy sin necesidad.

### Que es el cooldown?

Es el tiempo de espera (por defecto 60 minutos) despues de desactivar el proxy antes de que el plugin considere reactivarlo. Evita ciclos rapidos de activacion/desactivacion que podrian causar problemas de propagacion DNS.

### Para que sirve "Forzar Proxy OFF durante futbol"?

Esta opcion hace que el plugin desactive el proxy siempre que detecte bloqueos generales (General=SI), sin esperar a comprobar si tu dominio especifico esta bloqueado. Es util si sabes que tu sitio se ve afectado pero la deteccion automatica de tu IP no siempre funciona.

### Puedo controlar el bypass manualmente?

Si. En la pagina de Operacion tienes botones para:
- **Forzar Proxy OFF (DNS Only)**: Desactiva el proxy inmediatamente
- **Forzar Proxy ON (CDN)**: Reactiva el proxy inmediatamente
- Ambas acciones piden confirmacion antes de ejecutarse

### Afecta al SEO de mi sitio?

No deberia afectar negativamente. El plugin solo cambia temporalmente si el trafico pasa o no por el proxy de Cloudflare. El contenido y las URLs de tu sitio no cambian.

---

## Cron

### El cron no parece ejecutarse, que hago?

1. Verifica con el boton **Diagnostico WP-Cron** en la pagina de Operacion.
2. Comprueba si tu alojamiento tiene desactivado wp_cron (`DISABLE_WP_CRON` en wp-config.php).
3. Si tu sitio tiene poco trafico, configura un cron externo (ver [Cron y automatizacion](Cron-y-automatizacion)).

### Puedo usar wp_cron y cron externo a la vez?

Si, es seguro. Se ejecutara el que llegue primero y no hay conflictos.

### Que intervalo de cron debo configurar?

15 minutos es un buen balance entre reactividad y carga. Si los bloqueos suelen durar varias horas, 30 minutos tambien puede ser suficiente. No recomendamos menos de 5 minutos.

---

## Logs

### Donde se guardan los logs?

En `wp-content/uploads/cfbcolorvivo-logs/cfbcolorvivo-actions.log`, protegido con .htaccess contra acceso externo.

### Las IPs se guardan en los logs?

Las IPs se anonimizan automaticamente (GDPR). Solo se registran los primeros octetos: `203.0.xxx.xxx` para IPv4 y los primeros grupos para IPv6.

### Puedo desactivar los logs?

Si. En Configuracion, desmarca "Registro de acciones" y guarda. Los logs existentes no se borran al desactivar.

---

## Problemas comunes

### "Falta API Key/Token" al guardar

Asegurate de que has rellenado el campo API Key Global o Token. Si usas Global API Key, tambien necesitas el email.

### "Zone mismatch" al verificar

El Zone ID que has introducido corresponde a un dominio diferente al de tu WordPress. Verifica que el Zone ID es el correcto para tu dominio.

### "Error autenticando Global Key"

La combinacion de email y Global API Key no es correcta. Verifica ambos valores en tu perfil de Cloudflare.

### "verify failed" con API Token

El token no tiene los permisos correctos o ha expirado. Crea un nuevo token con los permisos necesarios (Zone:Read, DNS:Read, DNS:Edit).

### "Falta Account ID para token de cuenta"

Si seleccionas "API Token de cuenta" como tipo de autenticacion, debes rellenar el campo Account ID. Lo encuentras en la URL del dashboard de Cloudflare.

### "Entorno local detectado" en la pagina de Operacion

El plugin ha detectado que estas en un entorno de desarrollo (localhost, IP local, dominio .local, .test, etc.). Instala el plugin en un sitio con un dominio publico para utilizarlo.

### Los botones no funcionan / no pasa nada

1. Abre la consola del navegador (F12) para ver si hay errores de JavaScript.
2. Verifica que no hay conflictos con otros plugins desactivandolos temporalmente.
3. Comprueba que tu sesion de WordPress no ha expirado (recarga la pagina).

### El proxy no se reactiva despues del partido

Comprueba el cooldown configurado. Por defecto son 60 minutos despues de que el plugin detecte que ya no hay bloqueos. Revisa los logs para ver el motivo exacto.

---

## Desinstalacion

### Que pasa si desactivo el plugin?

Al **desactivar** (sin desinstalar):
- El proxy se reactiva (ON) en todos los registros seleccionados.
- El cron se detiene.
- La configuracion se mantiene para cuando lo reactives.

### Que pasa si desinstalo el plugin?

Al **desinstalar** desde la pagina de plugins:
- Se eliminan todas las opciones de la base de datos.
- Se eliminan los transients.
- Se borra el directorio de logs y su contenido.
- Se borra el directorio de datos locales.
- Se limpia el cron programado.

---

## Soporte

- **Autor**: David Carrero Fernandez-Baillo
- **Web**: [carrero.es](https://carrero.es)
- **Contacto**: [carrero.es/contacto/](https://carrero.es/contacto/)
- **Repositorio**: [github.com/dcarrero/cf-football-bypass](https://github.com/dcarrero/cf-football-bypass)
- **Issues**: Reporta problemas o sugerencias en el repositorio de GitHub.

