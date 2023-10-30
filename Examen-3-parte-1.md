Hemos logrado desplegar nuestra aplicación PetClinic en contenedores Docker de acuerdo a lo solicitado en la última clase, utilizando GitHub Container Registry (GHCR) y Azure Container Registry (ACR). Lo que nos permite tener nuestra aplicación empaquetada y lista para ser ejecutada en entornos de contenedores.

### Proceso de despliegue

#### 1. Construcción de la imagen Docker

Utilizamos GitHub Actions para construir nuestra imagen Docker. Los detalles de las acciones ejecutadas son:

- **GitHub Actions - Docker Image GHCR CI**: Esta acción se encarga de construir la imagen Docker y publicarla en GitHub Container Registry (GHCR). Se realizan en aproximadamente 50 segundos.

- **GitHub Actions - Docker Image ACR CI**: Esta acción construye la imagen Docker y la publica en Azure Container Registry (ACR). Se completan en alrededor de 2 minutos.

#### 2. Construcción y despliegue de la aplicación PetClinic

Utilizamos GitHub Actions para construir y desplegar la aplicación PetClinic. Aquí se puede observar lo que serían las acciones que componen esta segunda parte de lo que sería el despliegue de PetClinic:

- **GitHub Actions - PetClinic CI with Maven**: tomando alrededor de 54 segundos.

- **GitHub Actions - Build and deploy PetClinic app to Azure Web App**: completándose en aproximadamente 4 minutos.

- **GitHub Actions - Build and deploy PetClinic app to Azure Web App - gdlfsamuelemmanuel / deploy**: finalizando en alrededor de 30 segundos.

## LAS INSTRUCCIONES PARA PULLEAR LAS IMAGENES CONTENERIZADAS DESDE GHCR O AZCR ESTÁN EN EL README EN LA SECCIÓN DE BUILD COINTAINER