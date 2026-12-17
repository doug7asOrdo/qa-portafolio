# Test Plan - Open Library (Web)

## 1. Información del Proyecto
- Aplicación: Open Library (https://openlibrary.org/)
- Autor (QA): Douglas Ordoñez
- Fecha: 16/12/2026

## 2. Objetivo
El objetivo es validar el correcto funcionamiento, la usabilidad y la consistencia de las funcionalidades principales de búsqueda, filtrado, navegación, detalle de libros y autenticación en la aplicación web Open Library, asegurando una buena experiencia para el usuario final e identificando posibles defectos funcionales o visuales mediante pruebas seguras y no destructivas.

## 3. Alcance (In Scope - Qué SÍ se va a probar)
- Módulo 1: Búsqueda de libros por título, autor, ISBN, sin resultados, caracteres especiales.
- Módulo 2: Filtros, ordenamiento y paginación de resultados.
- Módulo 3: Página de detalle de libro con la información, ediciones, enlaces.
- Módulo 4: Navegación general, categorías (Browse) y cambio de idioma.
- Módulo 5: Validaciones de Login pruebas negativas y, opcionalmente, cuenta personal.

## 4. Fuera de Alcance (Out of Scope - Qué NO se va a probar)
- Edición o creación de registros públicos de libros (ambiente de producción real)
- Pruebas de carga, estrés o rendimiento masivo
- Pruebas de seguridad intrusivas / penetración
- Creación de cuentas falsas masivas

## 5. Tipos de Prueba
(Ej: Funcional, Positiva, Negativa, Casos Borde, UI/Usabilidad, Navegación)

## 6. Entorno de Pruebas (Test Environment)
- Sistema Operativo: Windows
- Navegador y versión: Edge / Chrome + versión)
- Dispositivo: Desktop y Laptop.

## 7. Herramientas
- Diseño de casos de prueba: Microsoft Excel
- Control de versiones: Git y GitHub (Conventional Commits)
- Evidencias: Capturas de pantalla

## 8. Criterios de Entrada y Salida
- Entrada: sitio web accesible y conexión estable a internet.
- Salida: 100% de los casos de prueba diseñados ejecutados, evidencias guardadas y bugs encontrados documentados.