# Estrategias de Branching

## Ramas Principales

- **main**: Rama principal donde se despliega la versión estable.
- **develop**: Rama de desarrollo donde se integran las nuevas funcionalidades.

## Flujo de Trabajo

1. Crea una rama `feature/` para trabajar en una nueva funcionalidad.
2. Realiza commits siguiendo las convenciones de nomenclatura.
3. Crea un 'pull request' desde `feature/` a `develop`.
4. Una vez aprobado, mergea el 'pull request' en `develop`.
5. Para una nueva versión, crea una rama `release/` desde `develop` y mergea en `main`.