La estrategia de branching es fundamental para asegurar un desarrollo ordenado y eficiente en el proyecto de implementación del Sistema de Gestión Veterinaria en **VetCare Solutions**. Adoptaremos **Git Flow** como la estrategia de branching principal, la cual proporciona un marco estructurado que facilita la colaboración, la gestión de versiones y el despliegue continuo. Esta estrategia se adapta bien a un entorno donde se implementan múltiples microservicios, permitiendo manejar diversas características y correcciones de manera organizada.

## Estructura de Branching

### 1. Ramas Principales
- **`main`**: 
  - Esta rama representa la versión estable y en producción del sistema. Cualquier cambio en esta rama debe estar completamente probado y aprobado.
  - Se utilizará para desplegar la versión del sistema que está actualmente en producción.

- **`develop`**: 
  - Esta rama es la base para el desarrollo activo. Aquí se integran todas las características y mejoras que están siendo desarrolladas.
  - Se asegurará que el código en esta rama esté siempre en un estado que pueda ser desplegado, aunque no esté en producción.

### 2. Ramas de Características (Feature Branches)
- **Convención**: 
  - Se crearán ramas a partir de `develop` con el formato `feature/[nombre-descriptivo]`.
  - Ejemplo: `feature/gestión-clientes`, `feature/facturación`.

- **Descripción**:
  - Estas ramas se utilizan para el desarrollo de nuevas características. Cada característica debe ser desarrollada en su propia rama para facilitar la revisión y evitar conflictos.

### 3. Ramas de Corrección (Hotfix Branches)
- **Convención**: 
  - Se crearán ramas a partir de `main` con el formato `hotfix/[nombre-descriptivo]`.
  - Ejemplo: `hotfix/corrección-error-pago`.

- **Descripción**:
  - Estas ramas se utilizan para solucionar problemas críticos que requieren una atención inmediata en producción. Una vez que se ha realizado la corrección, se fusionarán tanto en `main` como en `develop`.

### 4. Ramas de Liberación (Release Branches)
- **Convención**: 
  - Se crearán ramas a partir de `develop` con el formato `release/[número-de-versión]`.
  - Ejemplo: `release/1.0.0`.

- **Descripción**:
  - Estas ramas se utilizan para preparar una nueva versión del software. En esta fase se realizan pruebas finales y correcciones menores. Al finalizar, se fusionarán en `main` y `develop`.

## Flujo de Trabajo

1. **Inicio de una nueva característica**:
   - Crear una nueva rama de características desde `develop`.
   - Realizar el desarrollo en esta rama.
   - Al finalizar, realizar un pull request (PR) hacia `develop`.

2. **Corrección de un error crítico**:
   - Crear una rama de hotfix desde `main`.
   - Realizar la corrección en esta rama.
   - Al finalizar, realizar un PR hacia `main` y también fusionar los cambios en `develop`.

3. **Preparación para una nueva versión**:
   - Crear una rama de liberación desde `develop`.
   - Realizar pruebas y correcciones en esta rama.
   - Al finalizar, realizar un PR hacia `main` y fusionar los cambios en `develop`.
