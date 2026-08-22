# Aodrag9

Aodrag9 es un cliente clásico basado en Visual Basic 6, organizado para facilitar mantenimiento, limpieza del código y futuras mejoras.  
Este repositorio contiene únicamente los archivos necesarios para compilar y trabajar con el proyecto, excluyendo recursos pesados mediante `.gitignore`.

## 📁 Estructura del proyecto

Aodrag9/
 ├── codigo/           # Código fuente del cliente
 ├── init/             # Inicialización y configuraciones internas
 ├── lib/              # Librerías necesarias para la ejecución
 ├── recursos/         # Gráficos, sonidos, scripts y mapas (sin .drag)
 ├── config.ini        # Configuración del cliente
 ├── client.vbp        # Proyecto VB6
 ├── client.vbw        # Workspace VB6
 └── .gitignore        # Ignora archivos pesados y binarios

## 🚫 Archivos excluidos

Este repositorio **no incluye**:

- Archivos `.drag` (música, ambiente, etc.)
- Archivos temporales o de caché de VB6
- Recursos mayores de 100 MB no permitidos por GitHub

Todo esto está gestionado mediante `.gitignore` para mantener el repositorio limpio y ligero.

## 🛠 Requisitos

- **Visual Basic 6**
- Dependencias OCX/DLL externas
- Sistema Windows compatible

## ▶️ Cómo ejecutar

1. Abre `client.vbp` en Visual Basic 6.  
2. Asegúrate de registrar las dependencias necesarias (`regsvr32 nombre.ocx`).  
3. Ejecuta el proyecto desde el IDE o compílalo.

## 📌 Estado del proyecto

Este repositorio está en proceso de limpieza y reorganización para facilitar su mantenimiento y futuras actualizaciones.

## 📜 Licencia

Puedes añadir aquí la licencia que prefieras (MIT, GPL, etc.).
