# Instrucciones para el Examen 2

### [Link del Proyecto](https://gdlfsamuelemmanuel.azurewebsites.net)

---

## Cobertura de Código

Para verificar la cobertura del código, utilizamos Jacoco. Asegúrate de haber instalado la dependencia en el `pom.xml`.

![Jacoco Dependency](https://github.com/ElManuel25/hello-webapp-230824114908/assets/101070451/4661b70d-254a-47cc-a2a0-1796bab1b9db)

Actualmente, el proyecto tiene una cobertura de pruebas del 72.64%. Si quieres cambiar el umbral de aceptación de cobertura debes cambiar la opción que en la imagen dice "minimum-coverage: 80%"

![Code Coverage Azure](https://github.com/ElManuel25/hello-webapp-230824114908/assets/101070451/1f078429-96d5-472f-adf0-de3f6ab37e62)

A continuación, puedes ver los resultados del análisis de cobertura:

![Coverage Results](https://github.com/ElManuel25/hello-webapp-230824114908/assets/101070451/debf85eb-8468-448c-b262-c0b710be10a9)

---

# Ignorar pruebas que fallan
Para verificar esto volvimos a agregar al código la prueba [OwnerControllerTests.java](https://github.com/ElManuel25/hello-webapp-230824114908/blob/maven/src/test/java/org/springframework/samples/petclinic/owner/OwnerControllerTests.java) que está en el path src/test/java/org/springframework/samples/petclinic/owner

Entonces si quieres verificar puedes descomentar las lineas:
 
__#run: mvn clean install__

__#run: mvn test__

y comentar las líneas

__run: mvn clean install -Dmaven.test.failure.ignore=true__

__run: mvn test -Dmaven.test.failure.ignore=true__

Esto resultará en que no se saltará la prueba que falla y por ende el despliegue se cancelará y visceversa.


![ignore failed tests](https://github.com/ElManuel25/hello-webapp-230824114908/assets/101070451/6dbabf09-9e94-49c3-adfd-3bfcc066f88c)


