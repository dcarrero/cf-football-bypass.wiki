# CF Football Bypass - Documentacion

Plugin de WordPress que automatiza el cambio entre modo **Proxied (CDN)** y **DNS Only** en Cloudflare cuando hay bloqueos masivos de IPs durante los partidos de futbol en Espana.

## Indice

- [**Inicio**](Home) - Esta pagina
- [**Instalacion**](Instalacion) - Como instalar y requisitos
- [**Configuracion de Cloudflare**](Configuracion-de-Cloudflare) - Tipos de API Key y como obtenerlas
- [**Configuracion del plugin**](Configuracion-del-plugin) - Ajustes del plugin en WordPress
- [**Uso y operacion**](Uso-y-operacion) - Pagina de operacion, acciones manuales y automaticas
- [**Cron y automatizacion**](Cron-y-automatizacion) - WP-Cron, cron externo y diagnostico
- [**Logs y monitorizacion**](Logs-y-monitorizacion) - Sistema de registro y retencion
- [**Preguntas frecuentes**](Preguntas-frecuentes) - FAQ y solucion de problemas

## Como funciona

1. El plugin consulta periodicamente el JSON de [hayahora.futbol](https://hayahora.futbol/) para saber si hay bloqueos activos.
2. Resuelve las IPs de tu dominio y las cruza con las IPs bloqueadas del JSON.
3. Si tu dominio esta afectado (o si activas el override por futbol general), desactiva el proxy de Cloudflare (DNS Only) en los registros seleccionados.
4. Cuando el bloqueo termina y pasa el periodo de enfriamiento, reactiva el proxy (CDN).

```
hayahora.futbol ─► Plugin comprueba ─► Dominio bloqueado? ─► SI ─► Proxy OFF (DNS Only)
                                                            ─► NO ─► Proxy ON (CDN)
```

## Requisitos

- WordPress 5.0 o superior
- PHP 7.4 o superior
- Una cuenta de Cloudflare con tu dominio configurado
- Credenciales de API de Cloudflare (ver [Configuracion de Cloudflare](Configuracion-de-Cloudflare))

## Autor

- [David Carrero Fernandez-Baillo](https://carrero.es)
- Plugin desarrollado por [Color Vivo](https://colorvivo.com)
- Repositorio: [github.com/dcarrero/cf-football-bypass](https://github.com/dcarrero/cf-football-bypass)
