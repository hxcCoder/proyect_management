User Management API (Node/TS)
-
Servicio de gestión de usuarios y autenticación diseñado para ser el núcleo de identidades en aplicaciones modulares. El objetivo principal de este repositorio es demostrar un flujo de desarrollo profesional, desde el diseño de la base de datos hasta la validación de endpoints.

🛠 Tech Stack & Decisiones
-
- *TypeScript 5.x*: Tipado estricto para reducir errores en tiempo de ejecución.

- *Express & Node.js*: Framework ligero para el manejo de rutas.

- *TypeORM (PostgreSQL)*: Implementación del patrón Data Mapper para desacoplar la base de datos de la lógica de negocio.

- *JWT & Bcrypt*: Seguridad basada en estándares para autenticación stateless.

- *Jest + Supertest*: Pruebas de integración que cubren el ciclo de vida de la petición.

Arquitectura
-

El código sigue una estructura de capas para facilitar el mantenimiento y los tests:

- *src/entities*: Modelos de datos y esquemas de base de datos.

- *src/services*: Lógica de negocio (donde ocurre la "magia").

- *src/controllers*: Manejo de entrada/salida HTTP.

- *src/middlewares*: Capa de seguridad y validación de tokens.

Quick Start
-

1. Requisitos
- Node.js v18+

- PostgreSQL (o Docker instalado)

2. Configuración
   
```bash
git clone https://github.com/hxcCoder/User-Management-and-Documentation.git
npm install
cp .env.example .env # Configura tus credenciales aquí
```

4. Ejecución

# Iniciar DB (vía Docker)

```bash
docker-compose up -d
```
# Modo desarrollo
```bash
npm run dev
```
🧪 Pruebas (Test Suite)
-

He implementado una suite de pruebas de integración para garantizar que las reglas de negocio se cumplan:

```bash
npm run test
```
Auth Flow: Registro, login y generación de tokens.

User Management: CRUD de usuarios y protección de rutas.
