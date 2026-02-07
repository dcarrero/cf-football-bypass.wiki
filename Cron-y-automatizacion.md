# Cron y automatizacion

El plugin necesita ejecutarse periodicamente para comprobar si hay bloqueos activos y actuar en consecuencia. Hay dos formas de conseguirlo: el cron interno de WordPress y un cron externo del servidor.

---

## WP-Cron (cron interno)

### Como funciona

WordPress tiene un sistema de cron interno (`wp_cron`) que se dispara cuando alguien visita el sitio. El plugin programa un evento recurrente (`cfbcolorvivo_check_football_status`) con el intervalo que configures (5-60 minutos).

### Limitaciones

- **Depende de las visitas.** Si tu sitio no recibe visitas durante varias horas, el cron no se ejecutara hasta la siguiente visita.
- **No es preciso.** El evento se dispara en la primera visita despues de que haya pasado el intervalo, no exactamente al minuto.
- Para la mayoria de sitios con trafico regular, esto es suficiente.

### Verificar que funciona

1. En la pagina de **Operacion**, pulsa **Diagnostico WP-Cron**.
2. Deberia mostrar:
   - Proxima ejecucion programada (fecha y hora)
   - Intervalo configurado
   - Si el hook esta correctamente registrado

Tambien puedes verificarlo en **Herramientas > Salud del sitio > Info > Eventos programados**, buscando `cfbcolorvivo_check_football_status`.

---

## Cron externo (recomendado para sitios con poco trafico)

Si tu sitio tiene poco trafico o necesitas que la comprobacion sea mas puntual, puedes configurar un cron real en tu servidor.

### Configuracion

1. Ve a **CF Football Bypass > Configuracion**.
2. Busca el campo **Token para cron externo**. El plugin genera un token automaticamente.
3. Copia la URL completa que se muestra debajo del campo.
4. Configura un cron en tu servidor:

```bash
*/15 * * * * curl -s "https://tudominio.com/wp-cron.php?cfbcolorvivo_cron=1&token=TU_TOKEN" > /dev/null 2>&1
```

### Cambiar el intervalo

Modifica el `*/15` segun tus necesidades:

| Valor | Frecuencia |
|-------|------------|
| `*/5 * * * *` | Cada 5 minutos |
| `*/10 * * * *` | Cada 10 minutos |
| `*/15 * * * *` | Cada 15 minutos (recomendado) |
| `*/30 * * * *` | Cada 30 minutos |
| `0 * * * *` | Cada hora |

### Seguridad del token

- El token se compara usando `hash_equals()` para prevenir ataques de timing.
- Si sospechas que el token se ha filtrado, borra el campo en Configuracion y guarda. Se generara uno nuevo automaticamente.
- Las IPs de los accesos por cron externo se registran en el log de forma anonimizada (GDPR).

### Endpoint protegido

El endpoint del cron externo:

- Solo acepta peticiones con el token correcto.
- Devuelve HTTP 403 si el token es invalido o falta.
- Devuelve HTTP 200 con el texto `CFB cron OK` si se ejecuta correctamente.
- Ejecuta exactamente la misma logica que el cron interno.

---

## Que hace cada ejecucion del cron

Cada vez que se ejecuta (sea por wp_cron o por cron externo), el plugin:

1. **Descarga** el JSON de `https://hayahora.futbol/estado/data.json`.
2. **Resuelve** las IPs del dominio del sitio.
3. **Cruza** las IPs del dominio con las IPs bloqueadas del JSON.
4. **Evalua** si debe desactivar o activar el proxy, teniendo en cuenta:
   - Si el dominio esta bloqueado directamente
   - Si el override por futbol general esta activo
   - Si hay IPs bloqueadas de comprobaciones anteriores que siguen activas
   - Si esta dentro del periodo de cooldown
5. **Modifica** el estado del proxy en Cloudflare para los registros seleccionados.
6. **Registra** la accion en el log (si el registro esta habilitado).

---

## Cooldown (periodo de enfriamiento)

El cooldown es un mecanismo de proteccion contra cambios rapidos:

- Cuando el plugin desactiva el proxy (DNS Only), empieza a contar el cooldown.
- Durante el cooldown, el proxy permanece en DNS Only aunque el JSON ya no reporte bloqueos.
- El cooldown por defecto es de **60 minutos** y se configura en la pestana de Configuracion (rango: 5-1440 minutos).
- Si durante el cooldown vuelven a detectarse bloqueos, el contador no se reinicia.

### Por que es importante

Los bloqueos de IPs pueden ser intermitentes. Sin cooldown, el proxy podria alternar rapidamente entre ON y OFF, provocando problemas de propagacion DNS y afectando a los visitantes.

---

## Desactivar WP-Cron nativo

Algunos alojamientos desactivan el wp_cron nativo anadiendo esto al `wp-config.php`:

```php
define('DISABLE_WP_CRON', true);
```

Si tu alojamiento hace esto, **debes** configurar el cron externo. De lo contrario, las comprobaciones automaticas no se ejecutaran.

---

## Combinacion de ambos crons

Es seguro tener ambos activos. Si el cron externo se ejecuta cada 15 minutos y wp_cron tambien intenta ejecutarse cada 15 minutos, simplemente se ejecutara el que llegue primero. No hay conflictos ni duplicaciones problematicas.

