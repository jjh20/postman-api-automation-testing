#API Automation & Testing Suite - The Cocktail DB

Este proyecto demuestra habilidades  e **QA Automation** utilizando **Postman** y **JavaScript**. Se validaron flujos lógicos, manejo de variables en múltiples niveles y aserciones automatizadas.

##Objetivos del Proyecto
- **Manejo de Scopes:** Implementación de variables Globales, de Ambiente y de Colección.
- **Dynamic Chaining:** Extracción de datos de una respuesta para peticiones subsecuentes.
- **Automated Testing:** Validación de Status Codes (200 OK), integridad de JSON y tipado de datos.

##Pruebas Automatizadas (Scripts)
- Validación de que la respuesta es un objeto JSON válido.
- Verificación del `idDrink` específico para garantizar la integridad de la búsqueda.
- Uso de `toLowerCase()` y `include()` para validaciones de strings robustas.

##Cómo ejecutar este proyecto
1. Importa la colección `.json` en Postman.
2. Importa el archivo de Environment `.json`.
3. Selecciona el ambiente `Cocktail-QA`.
4. Ejecuta el **Collection Runner** para ver todos los tests pasar en verde.

---
**Desarrollado por Jael - Estudiante de Ingeniería de Software (UNAPEC) & Tecnólogo ITLA.**
