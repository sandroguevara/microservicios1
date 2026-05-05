# AGENTS.md

## Panorama del repo
- Este workspace **no** es un monorepo Maven con agregador: en la raiz no hay `pom.xml` padre.
- Cada carpeta principal es un proyecto Maven independiente (cada uno con su propio `pom.xml` y `mvnw/mvnw.cmd`).
- Modulos:
  - Commons: `commons-microservicios`, `commons-alumnos`, `commons-examenes`
  - Infra: `microservicios-eureka`, `microservicios-gateway`, `microservicios-zuul`
  - Negocio: `microservicios-usuarios`, `microservicios-examenes`, `microservicios-cursos`, `microservicios-respuestas`

## Modulos y dependencias (orden de build)
- Instalar primero librerias compartidas (SNAPSHOT locales):
  1. `commons-microservicios`
  2. `commons-alumnos`
  3. `commons-examenes`
- Luego compilar/ejecutar microservicios que las consumen:
  - `microservicios-usuarios` -> `commons-alumnos`, `commons-microservicios`
  - `microservicios-examenes` -> `commons-examenes`, `commons-microservicios`
  - `microservicios-cursos` -> `commons-alumnos`, `commons-examenes`, `commons-microservicios`
  - `microservicios-respuestas` -> `commons-alumnos`, `commons-examenes`

## Comandos verificados (Windows)
- Ejecutar siempre desde la carpeta del modulo.
- Instalar commons:
  - `.\mvnw.cmd clean install -DskipTests`
- Test rapido de un modulo:
  - `.\mvnw.cmd test`
- Test de una clase:
  - `.\mvnw.cmd -Dtest=MicroserviciosCursosApplicationTests test`
- Levantar servicio:
  - `.\mvnw.cmd spring-boot:run`

## Orden de arranque local recomendado
1. Levantar `microservicios-eureka` (puerto `8761`).
2. Levantar microservicios de negocio (`usuarios`, `examenes`, `cursos`, `respuestas`).
3. Levantar **solo uno**: `microservicios-gateway` o `microservicios-zuul`.

## Configuracion operativa importante
- Eureka:
  - `microservicios-eureka` usa `server.port=8761`.
  - Los clientes apuntan a `http://localhost:8761/eureka`.
- Puertos:
  - `usuarios`, `examenes`, `cursos`, `respuestas` usan `server.port=${PORT:0}` (puerto aleatorio).
  - `gateway` y `zuul` usan ambos `server.port=8090` (colision si arrancan juntos).
- Base de datos (hardcoded en varios servicios):
  - URL: `jdbc:mysql://localhost:3307/db_microservicios_examenes`
  - Usuario: `root`
  - Password: `root`

## Enrutamiento API
- Gateway (`microservicios-gateway`) publica:
  - `/api/alumnos/**` -> `microservicio-usuarios`
  - `/api/cursos/**` -> `microservicio-cursos`
  - `/api/examenes/**` -> `microservicio-examenes`
  - `/api/respuestas/**` -> `microservicio-respuestas`
- Zuul (`microservicios-zuul`) expone las mismas rutas base.

## Codigo compartido y wiring relevante
- CRUD base reutilizable en `commons-microservicios`:
  - `CommonController`, `CommonService`, `CommonServiceImpl`
- `microservicios-cursos` usa Feign (`@EnableFeignClients`) y cliente:
  - `RespuestaFeignClient` (`microservicio-respuestas`)
- `microservicios-eureka` usa `@EnableEurekaServer`.
- `microservicios-zuul` usa `@EnableZuulProxy`.

## Gotchas para no perder tiempo
- No correr comandos Maven en la raiz esperando build global; ejecutar por modulo.
- Si faltan dependencias SNAPSHOT, reinstalar commons antes de servicios.
- Si falla arranque por puerto 8090, verificar que no esten levantados gateway y zuul simultaneamente.
- Los tests `@SpringBootTest` pueden requerir DB disponible segun el modulo.
