# Instalacion

## Metodo 1: Subir ZIP desde WordPress

1. Descarga el archivo `cf-football-bypass.zip` desde la [pagina de releases](https://github.com/dcarrero/cf-football-bypass/releases).
2. En tu WordPress, ve a **Plugins > Anadir nuevo > Subir plugin**.
3. Selecciona el archivo ZIP descargado y pulsa **Instalar ahora**.
4. Activa el plugin.

## Metodo 2: Subir por FTP/SFTP

1. Descarga y descomprime el ZIP.
2. Sube la carpeta `cf-football-bypass` a `wp-content/plugins/`.
3. Activa el plugin desde **Plugins > Plugins instalados**.

## Metodo 3: Desde el directorio de WordPress

Si el plugin esta disponible en el directorio oficial:

1. Ve a **Plugins > Anadir nuevo**.
2. Busca "CF Football Bypass".
3. Pulsa **Instalar ahora** y luego **Activar**.

## Despues de instalar

1. Ve a **CF Football Bypass > Configuracion** en el menu lateral.
2. Configura tus credenciales de Cloudflare (ver [Configuracion de Cloudflare](Configuracion-de-Cloudflare)).
3. Guarda los cambios. El plugin verificara automaticamente la conexion.
4. Ve a **CF Football Bypass > Operacion** y selecciona los registros DNS a gestionar.

## Desinstalacion

Al desinstalar el plugin desde WordPress:

- Se eliminan todas las opciones de la base de datos.
- Se eliminan los transients.
- Se borra el directorio de logs (`wp-content/uploads/cfbcolorvivo-logs/`).
- Se borra el directorio de datos locales (`wp-content/uploads/cfbcolorvivo/`).
- Se limpia el cron programado.

> **Nota:** Desactivar el plugin (sin desinstalar) restaura el proxy a ON en los registros seleccionados y detiene el cron, pero mantiene la configuracion.
