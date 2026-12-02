## Preguntas

### 1. Diferencia entre push y workflow

Push dispara el flujo de trabajo automáticamente cada vez que subes cambios de código (commits o etiquetas)
a una rama del repositorio. Workflow_dispatch permite ejecutarlo manualmente bajo demanda desde la interfaz
web o API de GitHub, ofreciendo la posibilidad de elegir la rama e introducir parámetros personalizados (inputs)
antes de lanzarlo.

### 2. Significado exit 1

exit 1 indica que el comando ha cometido un error.

### 3. Que he añadido en la parte 4 en la nueva rama

service: 'tasks-api'


### 4. ¿En qué se diferencia un push en tu rama de fusionar a main? ¿Por qué es mejor evitar los cambios directos en producción?

Un push sube los cambios a tu propia rama sin modificar main, mientras que un merge incorpora esos cambios a la rama principal.

Es mejor evitar cambios directos en producción porque pueden
introducir errores; las Pull Requests permiten revisar el código y ejecutar pruebas antes de integrarlo.


### 5. ¿Por qué las unitarias pueden pasar si SQL está roto?

Porque normalmente utilizan mocks que simulan el repositorio y no ejecutan las consultas SQL reales contra la base de datos.


### 6. ¿Cuándo merece la pena ejecutar un job más lento después de los tests rápidos?

Cuando necesitamos comprobar integraciones reales, como consultas SQL o conexiones a bases de datos, evitando gastar tiempo y recursos
si los tests rápidos ya han detectado errores.

### 7. Aclaración

La rama feature/pages está mal configurada a propósito.


### 8. Si nos metemos en: https://psosa3232.github.io/CI-CD/api/, nos aprece:

![Captura.png](Captura.png)



### 9. ¿La construcción de la imagen ha fallado?

No


### 10. ¿Qué paso del job ha fallado y por qué?

Falla Esperar a la versión (node scripts/wait-for-version.js http://localhost:3000 "$GITHUB_SHA" 90).
El contenedor arranca, intenta ejecutar node src/servidor.js, el proceso termina con error (MODULE_NOT_FOUND /
código distinto de cero) y el servidor HTTP en el puerto 3000 nunca responde antes del tiempo límite de 90 segundos.


### 11. ¿Qué dicen los logs de docker compose logs?

Muestran el error de Node.js al no encontrar el archivo src/servidor.js (por ejemplo, Error: Cannot find module '/app/src/servidor.js')
y el cierre o reinicio del contenedor según su política de reinicio.


### 12. Numero del sha creado y digest en el apartado 7



digest: sha256:771fff5272b943ffb418c438dad72a3639d9c755e95667b65336c96d409835eb


### 13. tres dependencias e identifica su nombre y versión en sbom.cdx.json

```java
"dependencies": [
{
"ref": "tasks-api-cicd@1.0.0",
"dependsOn": [
"tasks-api-cicd@1.0.0|@cyclonedx/cyclonedx-npm@4.2.1",
"tasks-api-cicd@1.0.0|@redocly/cli@1.34.24",
"tasks-api-cicd@1.0.0|@testcontainers/postgresql@10.28.0",
"tasks-api-cicd@1.0.0|c8@10.1.3",
"tasks-api-cicd@1.0.0|eslint@8.57.1",
"tasks-api-cicd@1.0.0|express@4.22.3",
"tasks-api-cicd@1.0.0|mkdirp@3.0.1",
"tasks-api-cicd@1.0.0|pg@8.23.1",
"tasks-api-cicd@1.0.0|prettier@3.10.1"
]
},
{
"ref": "tasks-api-cicd@1.0.0|@cyclonedx/cyclonedx-npm@4.2.1",
"dependsOn": [
"tasks-api-cicd@1.0.0|@cyclonedx/cyclonedx-library@10.5.1",
"tasks-api-cicd@1.0.0|ajv-formats-draft2019@1.6.1",
"tasks-api-cicd@1.0.0|ajv-formats@3.0.1",
"tasks-api-cicd@1.0.0|ajv@8.20.0",
"tasks-api-cicd@1.0.0|commander@14.0.3",
"tasks-api-cicd@1.0.0|libxmljs2@0.37.0",
"tasks-api-cicd@1.0.0|normalize-package-data@8.0.0",
"tasks-api-cicd@1.0.0|packageurl-js@2.0.1",
"tasks-api-cicd@1.0.0|spdx-expression-parse@4.0.0",
"tasks-api-cicd@1.0.0|xmlbuilder2@4.0.3"
]
},
{
"ref": "tasks-api-cicd@1.0.0|@testcontainers/postgresql@10.28.0",
"dependsOn": [
"tasks-api-cicd@1.0.0|testcontainers@10.28.0"
]
}
```

El archivo sbom.cdx.json contiene un inventario de los componentes y dependencias utilizados en el proyecto tasks-api-cicd.

He identificado tres dependencias:

- **Express:** versión 4.22.3.
- **ESLint:** versión 8.57.1.
- **Prettier:** versión 3.10.1.

Este inventario permite conocer qué dependencias utiliza el proyecto y qué versiones están instaladas, facilitando su seguimiento y la revisión de posibles vulnerabilidades.












