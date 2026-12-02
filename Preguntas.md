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











