# SEMACKRO — Plataforma de Intercambio de Servicios y Habilidades

Aplicación web full-stack para la gestión e intercambio de servicios y habilidades entre usuarios, con mensajería en tiempo real, videollamadas, reportes y control de permisos por rol.

## 📁 Estructura del Proyecto

- **`SemackroBackend/`**: API REST y servidor WebSocket (Node.js, Express 5, Socket.io, MySQL2, Passport Google OAuth, Cloudflare R2).
- **`SemackroFrontend/`**: Interfaz web estática/React con servidor de desarrollo local (`dev-server.js`).
- **`INICIO_RAPIDO.md`**: Guía paso a paso para configurar MySQL, variables de entorno y levantar el proyecto en local.

## 🚀 Inicio Rápido

Consulta [INICIO_RAPIDO.md](./INICIO_RAPIDO.md) para los requisitos previos y la configuración de la base de datos.

### Backend (`SemackroBackend`)

```bash
cd SemackroBackend
npm install
npm start        # Inicia el servidor principal (node server.js)
```

Script adicional disponible:
- `npm run db:create-onboarding-drivers` — Ejecuta `node scripts/create_onboarding_drivers.js`.

### Frontend (`SemackroFrontend`)

```bash
cd SemackroFrontend
npm install
npm run dev      # Inicia el servidor de desarrollo (node dev-server.js)
```
