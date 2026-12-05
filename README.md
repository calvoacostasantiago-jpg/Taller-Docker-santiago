# Cafetería El Grano

Taller de Docker, pruebas automatizadas y GitHub Actions.

**Estudiante:** Santiago Acosta Calvo · Ingeniería de Software · V semestre  
**Asignatura:** Pruebas de Software · Corporación Universitaria Alexander von Humboldt

## Ejecutar el sistema

1. Instalar e iniciar Docker con el complemento Docker Compose.
2. Copiar `.env.example` a `.env` y cambiar `POSTGRES_PASSWORD` por una contraseña local.
3. Desde la raíz del proyecto, ejecutar `docker compose up -d --build --wait`.
4. Abrir <http://localhost:8080>.

La imagen se construye con Java 25 y Maven, ejecuta las pruebas y copia el JAR a una imagen con JRE. La aplicación se ejecuta como usuario `cafeteria`. nginx publica el sitio y las rutas `/api/`; PostgreSQL y la API permanecen en la red interna.

## Pruebas

Con Java 25 y Maven, desde `api`:

```sh
mvn test
mvn test -Papi -Dapi.url=http://localhost:8080
```

La segunda orden requiere el sistema iniciado. Si no hay Java local, Docker ejecuta las pruebas durante la construcción. Para ejecutar las pruebas de API desde PowerShell, situado en la raíz del proyecto:

```powershell
docker run --rm --network cafeteria_interna -v "${PWD}/api:/proyecto" -w /proyecto -v cafeteria-m2:/root/.m2 maven:3.10-eclipse-temurin-25 mvn -B -ntp test -Papi -Dapi.url=http://web
```

Las pruebas cubren dominio, Mockito, capa web, JPA/H2, integración de Spring y HTTP contra nginx/API/PostgreSQL. Los fallos intencionales y sus correcciones se conservan en los pull requests `error-a` y `error-b`; los ejercicios se integran mediante `problema-i1` a `problema-i6`.

## Funcionalidades añadidas

| Operación | Ruta |
|---|---|
| Reponer unidades | `POST /api/productos/{id}/reposiciones` |
| Filtrar por precio, con límites incluidos | `GET /api/productos/rango?min=3000&max=5000` |
| Resumen del inventario | `GET /api/productos/resumen` |
| Totales de ventas agrupados | `GET /api/ventas/totales` |

Las ventas desde diez unidades reciben un 10 % de descuento con división entera. El resumen usa `long` para el valor del inventario. La página muestra el resumen y escapa los nombres antes de insertarlos en HTML.

## Configuración y datos

`STOCK_MINIMO` cambia el umbral del inventario y `WEB_PORT` el puerto publicado. Después de cambiar variables: `docker compose up -d` y, si se recreó la API, `docker compose restart web`.

- `docker compose down` conserva el volumen de PostgreSQL.
- `docker compose down -v` elimina los datos del proyecto.
- `.env` y `api/target/` están excluidos de Git.

## Integración continua

El workflow `.github/workflows/ci.yml` ejecuta dos jobs: pruebas unitarias/integración y pruebas de API con Docker Compose. El segundo depende del primero. Configurar el secreto de repositorio `DB_PASSWORD` antes de ejecutar el pipeline; su valor no se incluye en el código. Los reportes se publican como `reportes-pruebas` y `reportes-api` durante siete días.

Repositorio: <https://github.com/calvoacostasantiago-jpg/Taller-Docker-santiago>
