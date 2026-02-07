# Logs y monitorizacion

El plugin incluye un sistema de registro de acciones que permite auditar todo lo que hace, tanto automatica como manualmente.

---

## Acceder a los logs

Ve a **CF Football Bypass > Logs** en el menu lateral de WordPress. Se muestra una tabla con los 250 eventos mas recientes, ordenados del mas nuevo al mas antiguo.

---

## Informacion de cada evento

| Columna | Descripcion |
|---------|-------------|
| **Fecha** | Fecha y hora del evento (hora local de WordPress) |
| **Tipo** | Categoria del evento (ver tipos abajo) |
| **Mensaje** | Descripcion legible del evento |
| **Contexto** | Datos adicionales en formato JSON (usuario, IPs, detalles tecnicos) |

### Tipos de eventos

| Tipo | Que registra |
|------|-------------|
| `cron` | Ejecucion del cron interno (wp_cron) |
| `external_cron` | Ejecucion del cron externo |
| `manual` | Acciones manuales desde la pagina de Operacion |
| `deactivation` | Desactivacion del plugin |
| `info` | Eventos informativos generales |

---

## Donde se almacenan

Los logs se guardan en:

```
wp-content/uploads/cfbcolorvivo-logs/cfbcolorvivo-actions.log
```

### Proteccion

El directorio de logs esta protegido con:

- **`.htaccess`**: Bloquea el acceso HTTP a archivos `.log` y `.txt`.
- **`index.php`**: Previene el listado de directorios.
- Los archivos solo son accesibles desde el panel de administracion de WordPress.

### Formato

Cada linea del archivo es un objeto JSON independiente:

```json
{"time":"2025-05-15 20:30:00","type":"cron","message":"Auto-check completado","context":{"general":"SI","domain":"NO","registros":3}}
```

---

## Configurar el registro

En **CF Football Bypass > Configuracion**:

| Ajuste | Descripcion | Valor por defecto |
|--------|-------------|-------------------|
| **Registro de acciones** | Activa o desactiva el logging | Activado |
| **Retencion de logs (dias)** | Dias que se conservan los registros | 30 |

### Desactivar el registro

Desmarca "Guardar acciones en el registro" y guarda. No se registraran mas eventos. Los logs existentes no se borran al desactivar.

### Cambiar la retencion

Puedes ajustar la retencion entre 1 y 365 dias. Los registros mas antiguos se eliminan automaticamente. La limpieza se ejecuta como maximo una vez al dia para no afectar al rendimiento.

---

## Anonimizacion de IPs (GDPR)

Las IPs registradas en los logs se anonimizan automaticamente:

- **IPv4**: Se ocultan los ultimos dos octetos. Ejemplo: `203.0.xxx.xxx`
- **IPv6**: Se ocultan los ultimos cinco grupos. Ejemplo: `2001:0db8:85a3:xxxx:xxxx:xxxx:xxxx:xxxx`

Esto cumple con las recomendaciones del RGPD para la minimizacion de datos personales.

---

## Que se registra

### En cada comprobacion automatica (cron)

- Estado general de bloqueos (SI/NO)
- Estado del dominio (SI/NO)
- Numero de registros seleccionados
- Si el bypass esta activo
- Motivo de la accion (domain_blocked, cooldown, override, etc.)
- Registros cambiados y su resultado
- Ultimo cambio del bypass

### En acciones manuales

- Que boton se pulso
- Quien lo hizo (usuario de WordPress)
- Resultado de la accion
- Numero de registros afectados

### En cron externo

- IP anonimizada del origen de la peticion

---

## Borrar los logs

Hay dos formas:

1. **Resetear configuracion**: En Configuracion, marca "Resetear configuracion" y guarda. Esto borra toda la configuracion incluyendo los logs.

2. **Desinstalar el plugin**: Al desinstalar (no desactivar) desde la pagina de plugins de WordPress, se eliminan automaticamente los logs, el directorio, y toda la configuracion.

---

## Monitorizacion desde WP-Debug

Ademas del log propio, si tienes `WP_DEBUG` y `WP_DEBUG_LOG` activados en `wp-config.php`, el plugin escribe mensajes con el prefijo `[CFB]` en el log de debug de WordPress (`wp-content/debug.log`). Estos mensajes se convierten automaticamente a ASCII para evitar problemas de codificacion en el log del sistema.

