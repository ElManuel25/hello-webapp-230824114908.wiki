Para la app de petclinic que se usará para atender a 10000 usuarios concurrentes en Alemania durante 24 horas usamos los siguientes 3 servicios presentados en las siguiente tabla, tuvimos en cuenta la ubicacion de los servicios, la funcionalidad y el precio.

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/emmve/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/emmve/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">



Microsoft   Azure Estimate |   |   |   |  
-- | -- | -- | -- | --
CI/CD for Azure Web   Apps |   |   |   |  
Service   category | Service type |  Region | Description | Estimated monthly cost / Estimated upfront cost
Compute | App Service |    Germany West Central | Nivel Basic; 1 B1 (1 núcleos,   1.75 GB de RAM, 10 GB de almacenamiento) x 1 Mes; Sistema operativo   Linux; 0 SSL SNI Conexiones; 0 IP SSL Conexiones; 1 Dominios personalizados;   1 Certificados SLL estándar; 0 Certificados SSL con caracteres comodín | $13,15 / $81,98
Bases de   datos | Azure Database for PostgreSQL |    Germany West Central | Implementación de Servidor   único, Nivel Uso general, 1 Gen 5 (2 vCore) x 730 Horas, almacenamientoc de 5   GiB, 100 GiB almacenamiento de copia de seguridad adicional: redundancia LRS | $164,72 / $0,00
Compute | Azure Kubernetes Service (AKS) |    Germany West Central | Estándar; Administración de   clústeres para 1 clústeres; 1 DS2 v2 (2 vCPU, 7 GB de RAM) x 730   Horas (Pago por uso), Linux; 1 disco de sistema operativo administrado – E2 | $170,69 / $0,00
Support |   |    Support |   | $0,00 / $0,00
  |   |    Licensing Program | Microsoft Customer Agreement   (MCA) |   |  
  |   |    Billing Account |   |   |  
  |   |    Billing Profile |   |   |  
  |   |    Total Monthly |   | $348,56 / $81,98
  |   |    Total Annually |   | $4.264,72 |  




</body>

</html>

Hemos seleccionado un nivel Basic con una instancia B1 que proporciona 1 núcleo, 1.75 GB de RAM y 10 GB de almacenamiento, ya que esto es suficiente para alojar la aplicación PetClinic y manejar el tráfico esperado. A su vez, al ser Azure App Service una opción sólida para alojar aplicaciones web, elección de la región en Germany West Central garantiza que los usuarios en Alemania tengan una baja latencia, lo cual mejora la experiencia de estos. Tambien, el nivel Basic es adecuado para aplicaciones pequeñas a medianas y ofrece una solución rentable. Con una estimación mensual de $13.15, este servicio es una muy buena elección económica para alojar nuestra app.

Tambien hemos seleccionado una implementación de servidor único en el nivel de uso general con 1 Gen 5 (2 vCore) y se ha considerado el almacenamiento de 5 GiB con 100 GiB de almacenamiento de copia de seguridad adicional con redundancia LRS, ya que para una aplicación como PetClinic, que almacena datos de usuarios y mascotas, es muy importante contar con una base de datos que sea segura y confiable. En este caso, Azure Database for PostgreSQL es una base de datos que ofrece alta aquello que buscamos, seguridad y confiabilidad.

Por último, seleccionamos un clúster estándar con 1 nodo DS2 v2 (2 vCPU, 7 GB de RAM) y un disco de sistema operativo administrado,
Porque Azure Kubernetes Service es una excelente opción en caso de que nuestra app se ejecute en contenedores, lo cual si sucede. También podemos ver que AKS proporciona buena escalabilidad y administración de contenedores Docker. Además que, al haber elegido Germany West Central, favorece una vez más el plus de baja latencia para los usuarios en Alemania. Con una estimación mensual de $170.69, nos parece una inversión adecuada para ayudar a garantizar la escalabilidad y el rendimiento de la app.