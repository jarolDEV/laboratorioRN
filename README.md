# Laboratorio React Native - App Fruit

Aplicación móvil desarrollada con React Native y Expo para la gestión de productos y usuarios.

## 🚀 Características

- Pantalla de bienvenida con navegación
- Registro de usuarios
- Registro de productos
- Navegación con tabs y stack

## 📋 Requisitos

- Node.js (v16 o superior)
- npm o yarn
- Expo CLI

## 🔧 Instalación

1. Clona el repositorio:
```bash
git clone https://github.com/jarolDEV/laboratorioRN.git
cd laboratorioRN
```

2. Instala las dependencias:
```bash
npm install
```

3. Inicia la aplicación:
```bash
npm start
```

## 📱 Scripts disponibles

| Comando | Descripción |
|---------|-------------|
| `npm start` | Inicia el servidor de desarrollo de Expo |
| `npm run android` | Inicia la app en Android |
| `npm run ios` | Inicia la app en iOS |
| `npm run web` | Inicia la app en el navegador |

## 📂 Estructura del proyecto

```
laboratorioRN/
├── App.js                  # Punto de entrada de la aplicación
├── Navegacion.js           # Configuración de navegación
├── Navegacion/             # Pantallas de la aplicación
│   ├── Login.js            # Pantalla de bienvenida
│   ├── RegistrarProducto.js # Formulario de productos
│   ├── RegistrarUsuario.js # Formulario de registro
│   ├── img_fondo.jpg       # Imagen de fondo
│   └── logo_fruit.png      # Logo de la aplicación
├── assets/                 # Recursos estáticos
├── app.json               # Configuración de Expo
└── package.json           # Dependencias del proyecto
```

## 🛠️ Tecnologías utilizadas

- [React Native](https://reactnative.dev/)
- [Expo](https://expo.dev/)
- [React Navigation](https://reactnavigation.org/)
- [Expo Linear Gradient](https://docs.expo.dev/versions/latest/sdk/linear-gradient/)
- [React Native Paper](https://reactnativepaper.com/)

## 📄 Licencia

Este proyecto está bajo la Licencia MIT.