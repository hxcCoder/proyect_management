Proyecto Backend- Gestión de Usuarios
---
Este es un backend robusto y modular desarrollado con Node.js, Express y PostgreSQL. Está diseñado para gestionar usuarios, roles y autenticación, siguiendo estándares de la industria y las mejores prácticas de desarrollo.

Características
---
- *Seguridad y Autenticación*: Implementación de JWT para el control de acceso y bcrypt para el almacenamiento seguro de contraseñas.

- *Arquitectura Escalable*: Código organizado en capas (rutas, controladores y modelos) para facilitar el mantenimiento y la escalabilidad.

- *Tipado Fuerte*: Desarrollado en TypeScript para una mayor seguridad y legibilidad del código.

- *Mapeo Objeto-Relacional*: Uso de TypeORM para una interacción fluida y orientada a objetos con la base de datos PostgreSQL.

- *Pruebas Automatizadas*: Cobertura de tests unitarios y de integración con Jest y Supertest, garantizando la fiabilidad de los endpoints.

- *Contenerización*: Configuración lista para Docker, simplificando el entorno de desarrollo y el despliegue.

⚙️ Tecnologías
---
*Runtime*: Node.js

*Framework*: Express

*Base de Datos*: PostgreSQL

*ORM*: TypeORM

*Lenguaje*: TypeScript

*Autenticación*: JWT (jose), bcrypt

*Testing*: Jest, Supertest

Instalación y Uso
---
Clona el repositorio:

```bash
git clone https://github.com/hxcCoder/proyect_management.git
cd proyect_management
```
Instala las dependencias:

```bash
npm install
```

Crea un archivo .env en la raíz del proyecto y añade tus variables de entorno:


```bash
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_USER=tu_usuario
DB_PASSWORD=tu_contraseña
DB_NAME=tu_base_de_datos
JWT_SECRET=tu_secreto_secreto
JWT_EXPIRES_IN=1d
```

Inicia la base de datos. Si tienes Docker instalado, usa:

```bash

docker-compose up -d
Ejecuta el servidor en modo desarrollo:

```
```bash
npm run dev
```

🧪 Pruebas Automatizadas
---
Para ejecutar los tests, usa el siguiente comando. Se han configurado pruebas de integración para los endpoints de registro, login y gestión de usuarios.

```bash

npm run test

```
👤 Autor
---
Benjamin Millalonco - GitHub
