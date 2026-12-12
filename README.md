# Ferretería Los Maestros - Backend

Backend de la tienda Ferretería Los Maestros (DSY1104 Desarrollo Fullstack II, Duoc UC). Está dividido en microservicios Spring Boot independientes: cada uno tiene su carpeta, su `pom.xml`, su `application.properties`, su puerto y su base de datos.

El frontend está en https://github.com/GiuliannoInostroza/front-ferreteria-los-maestros

| Microservicio | Carpeta | Puerto | Base de datos | Responsable | Estado |
|---|---|---|---|---|---|
| Usuarios y autenticación | `ms-usuarios` | 8090 | `db_usuarios` | Giulianno Inostroza | Listo |
| Catálogo | `ms-catalogo` | 8091 | `db_catalogo` | Nicolás Pérez | Listo |
| Pedidos | `ms-pedidos` | 8092 | `db_pedidos` | Giulianno Inostroza | Listo |
| Cuentas corrientes | `ms-cuentas` | 8093 | `db_cuentas` | Nicolás Pérez | Listo |
| Contenido | `ms-contenido` | 8094 | `db_contenido` | Agustín Pérez | Listo |

## Cómo se reparte la seguridad (Guía 17)

- `ms-usuarios` es el servicio de autenticación: guarda los usuarios con su contraseña en BCrypt, recibe el login y **emite** el JWT (emisor `ms-usuarios`, correo como `subject` y el claim `rol`). También protege su propia administración de usuarios.
- Los demás microservicios son servicios de recursos: **validan** el JWT con la misma `JWT_SECRET` y exigen el emisor `ms-usuarios`, sin consultar la base de usuarios.
- El token dura 1 hora (`app.jwt.expiration-ms=3600000`). Se renueva con `POST /api/v1/auth/renovar`, que exige un token todavía vigente, vuelve a leer al usuario en la base (si fue desactivado responde 401; si le cambiaron el rol, el token nuevo trae el rol actual) y entrega un token nuevo de 1 hora. React lo pide cinco minutos antes del vencimiento. Un token vencido o alterado no se puede renovar: las API responden 401 y React vuelve a pedir el inicio de sesión.
- Roles: `Administrador`, `Vendedor` y `Cliente`.

## Variables de entorno

Cada microservicio lee sus claves desde el entorno; ninguna se escribe en el código ni en Git. En Linux se guardan en un `.env` dentro de la carpeta del microservicio (ignorado por Git) y se cargan con `set -a && . ./.env && set +a`.

| Variable | ms-usuarios | ms-pedidos | Uso |
|---|---|---|---|
| `DB_URL` | opcional | opcional | Dirección de la base, si no es la local |
| `DB_USER` | sí | sí | Cuenta de MySQL del servicio |
| `DB_PASSWORD` | sí | sí | Contraseña de esa cuenta |
| `JWT_SECRET` | sí | sí | Clave Base64 de 32 bytes, **la misma** en todos los microservicios |
| `ADMIN_CORREO` | opcional | no | Correo del administrador inicial |
| `ADMIN_PASSWORD` | sí | no | Contraseña del administrador inicial |

La `JWT_SECRET` se genera una sola vez y se comparte por privado con el equipo:

```bash
openssl rand -base64 32
```

## Crear las bases de datos

En el cliente MySQL o MariaDB, con un usuario administrador (`sudo mariadb` en Linux):

```sql
CREATE DATABASE db_usuarios CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'usuarios_app'@'localhost' IDENTIFIED BY 'CAMBIAR_CLAVE';
GRANT ALL PRIVILEGES ON db_usuarios.* TO 'usuarios_app'@'localhost';

CREATE DATABASE db_pedidos CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'pedidos_app'@'localhost' IDENTIFIED BY 'CAMBIAR_CLAVE';
GRANT ALL PRIVILEGES ON db_pedidos.* TO 'pedidos_app'@'localhost';

FLUSH PRIVILEGES;
```

## Levantar los microservicios

Cada uno en su propia terminal, dentro de su carpeta:

```bash
set -a && . ./.env && set +a
./mvnw spring-boot:run
```

En Windows (PowerShell), definir las variables con `$env:NOMBRE="valor"` y ejecutar `.\mvnw.cmd spring-boot:run`.

Maven y sus dependencias se descargan desde el mirror de Google de Maven Central (`.mvn/settings.xml`, cargado por `.mvn/maven.config`, y la dirección del wrapper en `.mvn/wrapper/maven-wrapper.properties`). Así compila también en redes que bloquean el repositorio oficial, como la de Duoc, sin configurar nada en cada computador.

Al iniciar por primera vez, `ms-usuarios` crea el administrador definido en `ADMIN_CORREO` y `ADMIN_PASSWORD`.

| Swagger | Dirección |
|---|---|
| ms-usuarios | http://localhost:8090/swagger-ui/index.html |
| ms-pedidos | http://localhost:8092/swagger-ui/index.html |

Para probar una ruta protegida en Swagger: ejecutar `POST /api/v1/auth/login` en ms-usuarios, copiar el `token`, presionar **Authorize** en el otro Swagger y pegarlo.

## Levantar con Docker

`docker-compose.yml` levanta los cinco microservicios, cada uno con su propia base MariaDB en un contenedor. ms-pedidos consulta precios y stock a ms-catalogo en `http://ms-catalogo:8091/api/v1`. Las claves van en `.env.docker` (ignorado por Git; los nombres están en `.env.docker.example` y en `docker-compose.yml`: `MARIADB_ROOT_PASSWORD`, `JWT_SECRET`, `ADMIN_PASSWORD` y la clave de la base de cada servicio).

```bash
for s in ms-usuarios ms-catalogo ms-pedidos ms-cuentas ms-contenido; do (cd $s && ./mvnw clean package -DskipTests); done
docker compose --env-file .env.docker up --build -d
```

Para detenerlos: `docker compose --env-file .env.docker down`. Los datos quedan en un volumen por base de datos.

## Versionado de la API

Todas las rutas llevan la versión en el camino: `/api/v1/...`. Si una versión futura cambia un contrato, se publica como `/api/v2/...` sin romper a los clientes que usan `v1`.

## Endpoints de ms-usuarios

| Operación | Método y ruta | Acceso | Respuesta |
|---|---|---|---|
| Iniciar sesión | POST /api/v1/auth/login | Público | 200 con token, 401 si las credenciales no sirven o la cuenta está inactiva |
| Crear cuenta | POST /api/v1/auth/registro | Público | 201 como Cliente, 409 si el correo ya existe |
| Renovar token | POST /api/v1/auth/renovar | Con sesión | 200 con un token nuevo de 1 hora, 401 si el token venció, fue alterado o la cuenta está inactiva |
| Listar usuarios | GET /api/v1/usuarios | Administrador | 200 |
| Buscar usuario | GET /api/v1/usuarios/{id} | Administrador | 200 o 404 |
| Crear usuario | POST /api/v1/usuarios | Administrador | 201, 400 o 409 |
| Editar, asignar rol o desactivar | PUT /api/v1/usuarios/{id} | Administrador | 200 o 404 |
| Eliminar usuario | DELETE /api/v1/usuarios/{id} | Administrador | 204 o 404 |

Las respuestas de usuarios nunca incluyen la contraseña.

## Endpoints de ms-pedidos

| Operación | Método y ruta | Acceso | Respuesta |
|---|---|---|---|
| Crear pedido | POST /api/v1/pedidos | Con sesión | 201 en estado Pendiente; el cliente sale del token |
| Mis pedidos | GET /api/v1/pedidos/mios | Con sesión | 200 con los pedidos del usuario del token |
| Listar pedidos | GET /api/v1/pedidos | Administrador y Vendedor | 200 |
| Buscar pedido | GET /api/v1/pedidos/{id} | Administrador y Vendedor | 200 o 404 |
| Cambiar estado | PUT /api/v1/pedidos/{id} | Administrador y Vendedor | 200 o 404 |

Estados: Pendiente, Confirmado, En preparación, Listo para retiro, En despacho, Entregado y Cancelado.

## Matriz de seguridad

| Prueba | Destino | Resultado esperado |
|---|---|---|
| Login válido | ms-usuarios 8090 | 200 y JWT |
| Login inválido | ms-usuarios 8090 | 401 |
| GET /api/v1/usuarios sin token | ms-usuarios 8090 | 401 |
| GET /api/v1/usuarios con token Cliente | ms-usuarios 8090 | 403 |
| GET /api/v1/usuarios con token Administrador | ms-usuarios 8090 | 200 |
| POST /api/v1/pedidos con token Cliente | ms-pedidos 8092 | 201 |
| GET /api/v1/pedidos con token Cliente | ms-pedidos 8092 | 403 |
| GET /api/v1/pedidos con token Vendedor | ms-pedidos 8092 | 200 |
| Token alterado | ms-pedidos 8092 | 401 |
| POST /api/v1/auth/renovar con token vigente | ms-usuarios 8090 | 200 y JWT nuevo |
| POST /api/v1/auth/renovar sin token | ms-usuarios 8090 | 401 |
