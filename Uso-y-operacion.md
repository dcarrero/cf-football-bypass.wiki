# Uso y operacion

La pagina de **Operacion** es el panel principal del plugin. Desde aqui puedes ver el estado actual, gestionar los registros DNS y ejecutar acciones manuales.

Accede desde el menu lateral de WordPress: **CF Football Bypass > Operacion**.

---

## Vista general

En la parte superior de la pagina se muestra:

- **Zona**: El Zone ID enmascarado (por seguridad solo se muestran los primeros y ultimos caracteres).
- **Auth**: El tipo de autenticacion en uso (Global Key, Token usuario o Token cuenta).
- **Dominio**: El dominio de tu WordPress.
- **Enlace al comprobador**: Abre hayahora.futbol con tu dominio precargado para verificar el estado en tiempo real.

---

## Tabla de registros DNS

La tabla muestra los registros DNS cacheados de tu zona en Cloudflare, filtrados a tipos **A**, **AAAA** y **CNAME**:

| Columna | Descripcion |
|---------|-------------|
| Checkbox | Marca los registros que quieres que el plugin gestione |
| Nombre | El nombre del registro (ej: `tudominio.com`, `www.tudominio.com`) |
| Tipo | A, AAAA o CNAME |
| Contenido | La IP o el destino del registro |
| Proxied | ON (CDN activo) o OFF (DNS Only) |
| TTL | Time To Live del registro |

### Seleccionar registros

1. Pulsa **Probar conexion y cargar DNS** para actualizar la tabla desde Cloudflare.
2. Marca con el checkbox los registros que quieres gestionar.
3. La seleccion se guarda automaticamente cuando ejecutas cualquier accion.

> **Consejo:** Normalmente solo necesitas seleccionar los registros del dominio principal y www. Otros registros como mail, ftp, etc., puedes dejarlos siempre proxied.

---

## Botones de accion

### Probar conexion y cargar DNS

- Conecta con la API de Cloudflare.
- Descarga los registros DNS de tu zona.
- Actualiza la tabla con los datos mas recientes.
- Util para verificar que las credenciales funcionan y para sincronizar registros nuevos.

### Comprobacion manual ahora

- Consulta el JSON de hayahora.futbol.
- Resuelve las IPs de tu dominio.
- Cruza las IPs con las bloqueadas.
- Muestra en la consola:
  - Hora de la ultima comprobacion
  - Si hay bloqueos generales (General)
  - Si tu dominio esta bloqueado (Dominio)
  - Ultima actualizacion del JSON de IPs
- **No modifica el proxy.** Solo informa.

### Forzar Proxy OFF (DNS Only)

- Requiere confirmacion antes de ejecutarse.
- Cambia el estado de los registros seleccionados a **DNS Only** (proxy desactivado).
- Usa esto en emergencias cuando necesitas desactivar el proxy manualmente sin esperar al cron.
- Registra la accion en el log con el usuario que la ejecuto.

### Forzar Proxy ON (CDN)

- Requiere confirmacion antes de ejecutarse.
- Reactiva el proxy en los registros seleccionados (CDN activo).
- Usa esto para restaurar el estado normal manualmente.
- Registra la accion en el log.

### Diagnostico WP-Cron

- Muestra informacion sobre el estado del cron del plugin:
  - Proxima ejecucion programada
  - Intervalo configurado
  - Si el cron esta correctamente registrado
- Ver mas detalles en [Cron y automatizacion](Cron-y-automatizacion).

---

## Panel de estado

Debajo de los botones se muestra un resumen en tiempo real:

| Campo | Descripcion |
|-------|-------------|
| **Hay bloqueos en algunas IPs ahora** | SI/NO. Indica si hayahora.futbol reporta bloqueos activos a nivel general |
| **Esta este dominio bloqueado?** | SI/NO. Indica si las IPs de tu dominio coinciden con IPs bloqueadas |
| **IPs** | Las IPs resueltas de tu dominio. Pulsa "Actualizar IPs" para refrescar |
| **Ultima actualizacion (JSON de IPs)** | Fecha y hora de la ultima actualizacion del JSON de hayahora.futbol |

---

## Flujo automatico

El plugin sigue esta logica en cada comprobacion (manual o por cron):

```
1. Consulta hayahora.futbol/estado/data.json
2. Hay bloqueos generales?
   ├── NO -> Comprobar cooldown
   │         ├── En cooldown -> Mantener DNS Only
   │         └── Fuera de cooldown -> Activar proxy (CDN)
   └── SI -> El dominio esta bloqueado?
             ├── SI -> Desactivar proxy (DNS Only)
             └── NO -> Override activo?
                       ├── SI -> Desactivar proxy (DNS Only)
                       └── NO -> Comprobar cooldown (si estaba activo)
```

---

## Sidebar

En la columna derecha de la pagina de Operacion se muestran enlaces utiles:

- **#LaLigaGate**: Enlaces a hayahora.futbol, LaLigaGate.com y la cuenta de X.
- **Servidores VPN**: Enlaces a servicios VPN (marcados como aff cuando son afiliados).
- **Noticias y actualidad**: Enlaces a medios sobre cloud, redes sociales y WordPress.
- **Enlaces de seguridad**: Herramientas de backup, gestion de contrasenas y seguridad.

---

## Deteccion de entorno local

Si el plugin detecta que estas en un entorno local (localhost, 127.0.0.1, dominios .local, .test, .ddev.site, etc.), la pagina de Operacion muestra un aviso indicando que necesitas un dominio publico para que el plugin funcione. Esto evita errores al intentar resolver DNS o llamar a la API de Cloudflare desde un entorno de desarrollo.

