# Configuracion de Cloudflare

El plugin necesita credenciales de la API de Cloudflare para poder leer y modificar los registros DNS de tu dominio. Hay **tres metodos de autenticacion** disponibles.

## Permisos minimos necesarios

Independientemente del metodo elegido, necesitas estos permisos:

| Permiso | Tipo | Para que |
|---------|------|----------|
| **Zone:Read** | Lectura | Verificar el acceso a tu zona |
| **DNS:Read** | Lectura | Listar los registros DNS |
| **DNS:Edit** | Escritura | Cambiar el estado proxied/DNS Only |

---

## Opcion 1: Global API Key

Es la forma mas sencilla pero menos segura, ya que la Global API Key tiene acceso completo a toda tu cuenta de Cloudflare.

### Como obtenerla

1. Inicia sesion en [dash.cloudflare.com](https://dash.cloudflare.com).
2. Pulsa en tu perfil (esquina superior derecha) > **Mi perfil**.
3. Ve a la pestana **API Tokens**.
4. En la seccion **Global API Key**, pulsa **Ver**.
5. Confirma tu contrasena y copia la clave.

### Configuracion en el plugin

| Campo | Valor |
|-------|-------|
| Tipo de autenticacion | `Global API Key` |
| Email | Tu email de Cloudflare |
| API Key Global o Token | La Global API Key copiada |
| Zone ID | El Zone ID de tu dominio |

### Headers que usa el plugin

```
X-Auth-Email: tu@email.com
X-Auth-Key: tu-global-api-key
```

> **Advertencia:** La Global API Key da acceso total a tu cuenta. Si es posible, usa un API Token con permisos limitados.

---

## Opcion 2: API Token de usuario

Es el metodo **recomendado**. Creas un token con permisos limitados solo a lo que necesita el plugin.

### Como crearlo

1. Inicia sesion en [dash.cloudflare.com](https://dash.cloudflare.com).
2. Ve a **Mi perfil > API Tokens**.
3. Pulsa **Crear token**.
4. Puedes usar la plantilla **Edit zone DNS** o crear uno personalizado:

#### Configuracion del token personalizado

| Parametro | Valor |
|-----------|-------|
| Nombre del token | `CF Football Bypass` (o el que prefieras) |
| Permisos | Zone - Zone - Read |
| | Zone - DNS - Edit |
| Recursos de zona | Include - Specific zone - `tu-dominio.com` |
| Filtro IP (opcional) | La IP de tu servidor (se muestra en Configuracion del plugin) |
| TTL (opcional) | Puedes poner fecha de expiracion si quieres |

5. Pulsa **Continuar** y luego **Crear token**.
6. **Copia el token inmediatamente.** No se volvera a mostrar.

### Configuracion en el plugin

| Campo | Valor |
|-------|-------|
| Tipo de autenticacion | `API Token de usuario (Bearer)` |
| Email | *(no necesario, se oculta)* |
| API Key Global o Token | El token copiado |
| Zone ID | El Zone ID de tu dominio |

### Headers que usa el plugin

```
Authorization: Bearer tu-api-token
```

### Verificacion

El plugin verifica el token usando:
```
GET https://api.cloudflare.com/client/v4/user/tokens/verify
```

---

## Opcion 3: API Token de cuenta (Account-owned)

Los tokens de cuenta son **independientes de cualquier usuario** y estan pensados para integraciones duraderas. Si el usuario que creo el token abandona la organizacion, el token sigue funcionando.

### Requisitos

- Debes tener el rol de **Super Administrator** en la cuenta de Cloudflare.

### Como crearlo

1. Inicia sesion en [dash.cloudflare.com](https://dash.cloudflare.com).
2. Ve a **Gestionar cuenta** (en el menu lateral izquierdo).
3. Busca **Account API Tokens**.
4. Pulsa **Crear token**.
5. Configura los permisos igual que en la opcion 2:

| Parametro | Valor |
|-----------|-------|
| Nombre del token | `CF Football Bypass (cuenta)` |
| Permisos | Zone - Zone - Read |
| | Zone - DNS - Edit |
| Recursos de zona | Include - Specific zone - `tu-dominio.com` |
| Filtro IP (opcional) | La IP de tu servidor |

6. Copia el token.

### Obtener el Account ID

El Account ID lo necesitas para que el plugin pueda verificar el token. Lo encuentras en:

- La URL del dashboard: `https://dash.cloudflare.com/XXXXXXXX` (el codigo alfanumerico despues de la barra)
- O en la pagina de vista general de tu dominio, en la columna derecha bajo **API**.

### Configuracion en el plugin

| Campo | Valor |
|-------|-------|
| Tipo de autenticacion | `API Token de cuenta (Bearer)` |
| Email | *(no necesario, se oculta)* |
| API Key Global o Token | El token de cuenta copiado |
| Zone ID | El Zone ID de tu dominio |
| Account ID | Tu Account ID de Cloudflare |

### Headers que usa el plugin

```
Authorization: Bearer tu-account-token
```

### Verificacion

El plugin verifica el token de cuenta usando:
```
GET https://api.cloudflare.com/client/v4/accounts/{account_id}/tokens/verify
```

> **Documentacion oficial:** [Account-owned API Tokens](https://developers.cloudflare.com/fundamentals/api/get-started/account-owned-tokens/)

---

## Donde encontrar el Zone ID

1. Inicia sesion en [dash.cloudflare.com](https://dash.cloudflare.com).
2. Selecciona tu dominio.
3. En la pagina de **Vista general**, busca en la columna derecha la seccion **API**.
4. Copia el **Zone ID**.

---

## Restringir el token por IP (recomendado)

Para mayor seguridad, puedes restringir tu API Token para que solo funcione desde la IP de tu servidor:

1. En la pagina de **Configuracion** del plugin, busca el campo **IP de salida del servidor**.
2. Copia la IP mostrada.
3. Al crear o editar tu token en Cloudflare, anade esa IP en el campo **Client IP Address Filtering**.

Esto impide que alguien use tu token desde otra ubicacion, incluso si lo obtuviera.

---

## Comparativa rapida

| Caracteristica | Global API Key | Token de usuario | Token de cuenta |
|---------------|---------------|-----------------|----------------|
| Permisos | Acceso total | Limitados | Limitados |
| Vinculado a | Cuenta completa | Un usuario | La cuenta |
| Requiere email | Si | No | No |
| Requiere Account ID | No | No | Si |
| Sobrevive si el usuario se va | Si | No | Si |
| Restriccion por IP | No | Si | Si |
| Recomendado para | Pruebas rapidas | Uso personal | Integraciones duraderas |
