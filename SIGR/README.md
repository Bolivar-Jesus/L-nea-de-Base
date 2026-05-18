# Sistema Integral de Gestión de Restaurante (SIGR)

## Descripción general

SIGR es una línea base académica para un proyecto de gestión de restaurante, diseñada para evidenciar buenas prácticas de gestión de configuración y control de versiones en un entorno universitario.

## Tecnologías utilizadas

- Node.js
- Express
- Arquitectura modular
- Estructura de carpetas organizada para futuros desarrollos

## Instrucciones básicas de instalación

1. Clonar el repositorio.
2. Ejecutar `npm install` en la raíz del proyecto.
3. Ejecutar `npm start` para iniciar la aplicación base.

## Módulos conceptuales incluidos

- **autenticación**: gestión inicial de acceso y perfiles de usuario.
- **pedidos**: estructura de controladores, modelos y rutas para manejar pedidos.
- **reservas**: base de organización para registrar y administrar reservas.
- **menú**: organización de datos del menú y modelos de platos.
- **reportes**: capa inicial para generación y organización de reportes.

## Estructura general del proyecto

```
SIGR/
├── src/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── middlewares/
│   ├── database/
│   ├── config/
│   ├── utils/
│   ├── validations/
│   └── app.js
├── public/
│   ├── css/
│   ├── js/
│   └── images/
├── views/
├── docs/
│   ├── database-structure.md
│   ├── deployment-guide.md
│   └── use-cases.md
├── tests/
├── .gitignore
├── package.json
├── README.md
├── CHANGELOG.md
├── LICENSE.txt
└── server.js
```

## Enlace GitHub

`https://github.com/Bolivar-Jesus/L-nea-de-Base/`  


## Línea base estable

Este proyecto representa una línea base estable preparada para documentación académica y control de versiones. Contiene la organización de carpetas y archivos iniciales sin lógica de negocio implementada.
