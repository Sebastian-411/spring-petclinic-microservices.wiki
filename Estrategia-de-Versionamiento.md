1. **Convención de Versionado**: 
   - Adoptar el **Versionado Semántico (SemVer)**, que sigue el formato `MAJOR.MINOR.PATCH`.
     - **MAJOR**: Se incrementa cuando se realizan cambios incompatibles en la API.
     - **MINOR**: Se incrementa cuando se agregan funcionalidades de manera compatible.
     - **PATCH**: Se incrementa para correcciones compatibles de errores.

2. **Asignación de Versiones**:
   - Las versiones se deben asignar en función del flujo de trabajo de branching. Por ejemplo:
     - Al fusionar una rama de liberación (`release`) en `main`, se asigna un nuevo número de versión.
     - Los cambios en ramas de hotfix se reflejan inmediatamente en la versión PATCH.

3. **Documentación de Cambios**:
   - Mantener un **CHANGELOG** donde se documente cada cambio significativo en el proyecto, especificando las versiones afectadas y la naturaleza de los cambios (nuevas características, correcciones, etc.).

4. **Automatización del Versionado**:
   - Implementar herramientas de CI/CD que automaticen el versionado al momento de hacer despliegues, utilizando scripts que extraigan la información de las ramas o commits para determinar la nueva versión.

5. **Prácticas de Release**:
   - Al preparar una nueva versión, se debe hacer un proceso de revisión que incluya pruebas exhaustivas.
   - El proceso de lanzamiento debe incluir una fase de documentación y comunicación a los stakeholders sobre las nuevas características y correcciones.

