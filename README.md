# Cafetería El Grano

Taller Docker y Pruebas de Software — Santiago Acosta Calvo, V semestre.

## Ejecutar

1. Copiar `.env.example` a `.env` y asignar una contraseña local.
2. Ejecutar `docker compose up -d --build --wait`.
3. Abrir http://localhost:8080.

## Pruebas

Las pruebas se ejecutan al construir la imagen. Con Java 25 y Maven: `cd api` y `mvn test`. Con el sistema iniciado: `mvn test -Papi`.

El pipeline usa el secreto `DB_PASSWORD` y conserva los reportes JUnit como artefactos.
