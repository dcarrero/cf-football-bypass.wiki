# Configuracion del plugin

Una vez que tienes las credenciales de Cloudflare configuradas (ver [Configuracion de Cloudflare](Configuracion-de-Cloudflare)), puedes ajustar el comportamiento del plugin desde **CF Football Bypass > Configuracion**.

---

## Credenciales de Cloudflare

| Campo | Descripcion |
|-------|-------------|
| **Tipo de autenticacion** | Global API Key, API Token de usuario o API Token de cuenta |
| **Email** | Solo visible si usas Global API Key |
| **API Key Global o Token** | Tu clave o token (se guarda cifrado, nunca se muestra en trazas) |
| **Zone ID** | El identificador de tu zona en Cloudflare |
| **Account ID** | Solo visible si usas API Token de cuenta |
| **IP de salida del servidor** | Se detecta automaticamente. Util para restringir tu API Token por IP |

Al guardar los cambios, el plugin **verifica automaticamente** la conexion con Cloudflare y muestra el resultado en la consola de la pagina de Configuracion.

---

## Ajustes del plugin

### Intervalo de comprobacion (minutos)

- Rango: **5 a 60 minutos**
- Valor recomendado: **15 minutos**
- Define cada cuanto tiempo el cron comprueba si hay bloqueos activos consultando hayahora.futbol.

### Intervalo tras desactivar Cloudflare (minutos)

- Rango: **5 a 1440 minutos** (24 horas)
- Valor por defecto: **60 minutos**
- Es el periodo de enfriamiento (cooldown). Despues de que el plugin desactive el proxy, esperara este tiempo antes de plantearse reactivarlo, incluso si el JSON ya no marca bloqueos.
- Evita ciclos rapidos de activacion/desactivacion.

### Forzar Proxy OFF durante futbol

- Checkbox desactivado por defecto.
- Cuando esta activado, el proxy se desactiva automaticamente cada vez que `hayahora.futbol` indica que hay bloqueos activos (General=SI), **sin esperar a que se detecte que tu dominio especifico esta bloqueado**.
- Util si sabes que tu sitio se bloquea durante el futbol pero la deteccion de IP no siempre funciona correctamente para tu caso.

### Registros DNS a gestionar

- Los registros DNS se seleccionan en la pestana **Operacion**, no en Configuracion.
- Aqui se muestra una nota informativa indicando donde seleccionarlos.

### Registro de acciones

- Checkbox activado por defecto.
- Guarda un log de todas las acciones del plugin (comprobaciones del cron, acciones manuales, cambios de proxy).
- Los registros se almacenan en `wp-content/uploads/cfbcolorvivo-logs/` protegidos con `.htaccess`.
- Se pueden ver en la pestana **Logs** del plugin.

### Retencion de logs (dias)

- Rango: **1 a 365 dias**
- Valor por defecto: **30 dias**
- Los registros mas antiguos se eliminan automaticamente (la limpieza se ejecuta como maximo una vez al dia).

### Token para cron externo

- Se genera automaticamente al instalar el plugin.
- Permite disparar la comprobacion desde un cron externo del servidor, sin depender de las visitas al sitio.
- Se muestra la URL completa lista para copiar, por ejemplo:
  ```
  https://tudominio.com/wp-cron.php?cfbcolorvivo_cron=1&token=TU_TOKEN
  ```
- Puedes regenerar el token borrando el campo y guardando los ajustes.
- Ver mas detalles en [Cron y automatizacion](Cron-y-automatizacion).

### Resetear configuracion

- Checkbox de seguridad que requiere confirmacion al guardar.
- **Elimina toda la configuracion**: credenciales, registros seleccionados, cache DNS, logs y token de cron.
- Tendras que volver a configurar el plugin desde cero.

---

## Verificacion automatica al guardar

Cada vez que pulsas **Guardar cambios y verificar**, el plugin ejecuta estas comprobaciones en orden:

1. **Verifica la autenticacion** con Cloudflare segun el tipo elegido.
2. **Accede a la zona** usando el Zone ID para confirmar permisos.
3. **Comprueba que el dominio coincide** con la zona configurada.
4. **Lista los registros DNS** para verificar el permiso de lectura.

El resultado se muestra en la consola al pie de la pagina. Si todo es correcto veras un aviso verde "Conexion OK". Si hay algun problema, un aviso rojo con el detalle del error.

---

## Consola de Configuracion

En la parte inferior de la pagina se muestra una consola con:

- El resultado de la ultima verificacion (fecha y hora incluidas).
- Los endpoints consultados y los codigos HTTP recibidos.
- El identificador `cf-ray` de cada peticion (util para soporte con Cloudflare).
- Mensajes de error detallados si algo falla.

