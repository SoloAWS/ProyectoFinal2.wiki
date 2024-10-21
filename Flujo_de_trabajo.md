
# Flujo de trabajo GitFlow y estrategia de versionamiento

## Estructura de repositorios

Nuestro proyecto utiliza la siguiente estructura de repositorios:

1. Un repositorio por microservicio. Repositorios disponibles este enlace: https://github.com/orgs/SoloAWS/repositories
2. Un repositorio para el despliegue de infraestructura en AWS (Infrastructure as Code). Disponible en: https://github.com/SoloAWS/cloud-infrastructure
3. Un repositorio para el frontend web. https://github.com/SoloAWS/frontend-angular-app
4. Un repositorio para el frontend móvil. Disponible en: https://github.com/SoloAWS/frontend-android-app 

## Flujo de trabajo: GitFlow

Utilizamos GitFlow como nuestro flujo de trabajo principal. Este enfoque incluye las siguientes ramas:

1. `main`: Representa el código en producción, siempre estable.
2. `develop`: Rama principal de desarrollo, donde se integran las nuevas características.
3. `feature/*`: Ramas para desarrollar nuevas características.
4. `release/*`: Ramas para preparar nuevas versiones para producción.
5. `hotfix/*`: Ramas para correcciones urgentes en producción.

Ejemplo repositorio de user-service

![image](https://github.com/user-attachments/assets/2a8b2477-a2e8-49dc-8adc-b1dc6b68be08)



El flujo de trabajo se caracteriza por:

1. El desarrollo principal ocurre en la rama `develop`.
2. Para cada nueva característica, se crea una rama `feature/` desde `develop`.
3. Las ramas `feature/` se fusionan de vuelta a `develop` cuando están completas.
4. Cuando `develop` está listo para una release, se crea una rama `release/`.
5. Las ramas `release/` permiten la preparación final y correcciones menores antes de la producción.
6. Una vez lista, la rama `release/` se fusiona tanto en `main` como en `develop`, y se etiqueta en `main`.
7. Si se detectan problemas en producción, se crea una rama `hotfix/` desde `main`.
8. Una vez completado, el `hotfix/` se fusiona tanto en `main` como en `develop`.

## Estrategia de versionamiento

Para mantener una gestión de versiones coherente:

1. Utilizamos Versionado Semántico (SemVer) para todos los componentes: MAJOR.MINOR.PATCH
   - MAJOR: cambios incompatibles con versiones anteriores
   - MINOR: nuevas funcionalidades compatibles con versiones anteriores
   - PATCH: correcciones de errores compatibles con versiones anteriores
2. Cada repositorio mantiene su propio número de versión.

## Proceso de integración y despliegue

1. Los cambios fusionados en `develop` desencadenan pruebas automatizadas.
2. Tras la fusión en `main`, se realiza el despliegue automático a producción.

Para cada microservicio se crearon dos acciones (GitHub Actions) que se ejecutan directamente en el repositorio.

![image](https://github.com/user-attachments/assets/581a91cf-9c52-42aa-9b1c-e986649413e8)

Una de las acciones esta encargada de hacer el despliegue en AWS. Ver ejemplo: https://github.com/SoloAWS/user-service/actions/workflows/deploy.yml

La otra acción está encargada de revisar el porcentaje de cobertura de pruebas. El resultado es publicado en Coveralls (requiere registro con cuenta GitHub) y ese resultado será el utilizado para uno de los entregables del cierre de sprint.
Ejemplo:

![image](https://github.com/user-attachments/assets/8c831ff3-5807-4275-b8c1-0228502862e1)

