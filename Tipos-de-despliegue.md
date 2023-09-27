# Tipos de Despliegue

### Autónomo

Un despliegue autónomo incluye la base de datos, la Consola de gestión y un agente desplegado en un único host. Este tipo de despliegue se utiliza normalmente para fines de evaluación y desarrollo. 

### Instalación de Producción Normal

Una instalación normal coloca la base de datos, la Consola de gestión y los agentes en distintos hosts. Este despliegue es el entorno de producción utilizado más habitualmente. 

### Instalación Escalonada

En un despliegue escalonado, normalmente hay tres despliegues normales:

1. **Desarrollo (Scratch o Sandbox):** el personal de desarrollo lo utiliza para crear proyectos nuevos. También se utiliza como el área inicial para las actualizaciones.
2. **Prueba:** el personal de desarrollo y asesoramiento de calidad lo utilizan para probar el sistema.
3. **Producción:** lo utiliza todo el personal para ejecutar trabajos en operaciones de negocio cotidianas. Los datos de Build Forge se exportan desde un nivel y se importan en el siguiente. 

### Estrategia de Despliegue Blue-Green

La **estrategia blue-green** es una de las opciones más reconocidas en estrategias de despliegue, basándose en la técnica del cambio de versiones de software de un sistema. Este plan de despliegue incluye una opción blue, que es la versión que se ejecuta, y la green, que indica la versión que se lanzará posteriormente. 

### Estrategia Ramped

La **estrategia ramped deployment** o implementación acelerada implica el cambio gradual de una versión hacia otra más reciente. Esta opción de implementación transiciona de forma lenta de una versión hacia la versión actualizada. 

### Estrategia Recreate

La **estrategia recreate** toma como base la técnica de eliminar la versión antigua de la aplicación con el fin de desarrollar instancias para la siguiente versión y que esta pueda funcionar de manera adecuada. A diferencia de otras estrategias de despliegue, la opción de recreate necesita un determinado periodo en el que la aplicación se encuentre inactiva, por lo que no suele utilizarse por quienes quieren evitar la suspensión del servicio en el despliegue de la estrategia.

### Estrategia Canary

La **estrategia de despliegue Canary** o canary deployment, es una metodología de implementación que tiene en cuenta factores como el tiempo de la versión que va a desplegar y el comportamiento. Esta estrategia de despliegue se basa en la implementación de modificaciones en pequeños subconjuntos de servidores antes de aplicarlos al resto. 
