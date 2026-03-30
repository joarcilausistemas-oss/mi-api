# Mi API REST de Usuarios

## Instalación
```
git clone <url-del-repo>
cd mi-api
npm install
```

## Ejecución
```
node index.js
```

## Autenticación
Todas las peticiones requieren el header:
```
x-api-key: mi-clave-secreta-2024
```

## Endpoints

| Método | Ruta              | Descripción          |
|--------|-------------------|----------------------|
| GET    | /usuarios         | Listar todos         |
| GET    | /usuarios/:id     | Obtener uno por ID   |
| POST   | /usuarios         | Crear usuario        |
| PUT    | /usuarios/:id     | Actualizar usuario   |
| DELETE | /usuarios/:id     | Eliminar usuario     |
| GET    | /usuarios?rol=X   | Filtrar por rol      |
## Análisis: readFileSync vs readFile (async)

`readFileSync` es síncrono y bloquea el hilo de Node.js hasta que termina de leer el archivo. Es simple pero en producción con muchas peticiones simultáneas puede generar cuellos de botella.

`readFile` con `fs.promises` es asíncrono y no bloquea el hilo, permitiendo que Node.js atienda otras peticiones mientras espera el disco. Es la práctica recomendada en producción usando `async/await`.
## Ejemplos de peticiones

### Listar todos los usuarios
GET /usuarios
Header: x-api-key: mi-clave-secreta-2024

### Obtener usuario por ID
GET /usuarios/1
Header: x-api-key: mi-clave-secreta-2024

### Crear usuario
POST /usuarios
Header: x-api-key: mi-clave-secreta-2024
Body:
{
  "nombre": "Pedro Pérez",
  "email": "pedro@empresa.com",
  "rol": "editor"
}

### Actualizar usuario
PUT /usuarios/1
Header: x-api-key: mi-clave-secreta-2024
Body:
{
  "nombre": "Ana García Actualizada"
}

### Eliminar usuario
DELETE /usuarios/2
Header: x-api-key: mi-clave-secreta-2024