# Explicación de archivo YAML CI/CD.

### General

Se detalla temas puntuales del archivo YAML de forma simple, no se busca explicar desde cero, solamente lo esencial para agregar funcionalidades al pipeline.

### Dónde visualizar github actions

En menú principal del repositorio, en el apartado **actions** se tiene la vista general de todos los pipelines que se ejecutan. Se puede acceder a cada uno de estos para ver en detalle qué ejecuiones realizan más sus respectivos logs.

Se puede obtener detalles de variables, errores, rutas, entre otras cosas útiles para monitorear un pipeline.

Cada pipeline cuenta con **steps** que son los escenarios donde ocurre un __conjunto de ejecuciones__. Cada step se le puede otorgar un nombre único además de especificar qué ejecuciones debe realizar. De referencia se puede tener la ejecución de comandos para un SO, en este caso los comandos se __agrupan__ dentro de un __contexto__ que serían los **steps**.

### Nombre archivo

deploy.yml

### Ubicación

__./.github/workflow/deploy.yml__

### Steps definidos en el pipeline

#### Definición de node.
 
![image](https://github.com/user-attachments/assets/d78fe06d-4ca0-4bd2-9892-e29905845e08)

Esto ocurre del lado de github, lo importante es **uses** la cual define el actions que instala node. Tener en cuenta que este engloba ciertas versiones.

Dentro de **with** se especifica las configuraciones respecto a node.

Step obligatorio para posteriormente ocupar node en lado de github.

#### Variables de entorno

![image](https://github.com/user-attachments/assets/08aa6a8f-fe70-4f82-8993-c9e563460ddd)

Se crea de lado de github archivo oculto **.env.local** el cual se le escriben las variables que se observan. Los valores están definidos en el apartado de **secrets & variables >> variables**.

Archivo destinado a activar o desactivar ciertas funciones de la app pyday.

#### Build de app

![image](https://github.com/user-attachments/assets/4a9ddae0-f5cc-49d8-9a25-d60c11babc1c)

Una vez en el paso de instalación de node, en este paso se ocupa los comando de la imagen para tener los archivos esenciales para poder levantar la app en ambiente de **producción**.

#### Copia de archivos a servidor

![image](https://github.com/user-attachments/assets/5ba5df41-dbda-4a78-be68-5d26537223b1)

En **uses** se define el actions encargado de mover los archivos hacia el servidor a través de **SSH**.

En este caso se ocupan secrets creadas en apartado **secrets & variables >> secrets**.

En **source** se indican los archivos y carpetas esenciales que se deben mover al servidor para que se pueda arrancar la app.

En **target** se indica la carpeta o ruta del servidor donde se deben dejar los archivos.

#### Iniciar app en servidor

![image](https://github.com/user-attachments/assets/c17e5e9e-0d02-4ba1-8206-eef7e5c4867d)

Se define actions para ocupar SSH.

Las variables mismo caso que el anterior, son secrets.

En **script** se define la ejecución que se realiza en el lado del servidor:

- `export NVM_DIR="$HOME/.nvm" & source "$NVM_DIR/nvm.sh"`: Exporta variable y recarga la shell actual para poder ocupar nvm.
- `nvm use 22`: Indica ocupar la versión node 22.
- `pm2 delete pydaydotcl || true`: elimina app _pydaydotcl_ de forma forzada.
- `pm2 start npm --name "pydaydotcl" -- start`: Inicia la app __pydaydotcl__.

#### Nuevo step

Para agregar un nuevo step respetar la estructura vista en los puntos previos, según el step, puede variar los **key** que componen el step.

Procurar siempre agregar la key **name** para tener el contexto de qué se ejecuta en el pipeline.

Para buscar más actions visitar la siguiente [docu oficial](https://github.com/actions).

### Arranque en Servidor

Está configurado **PM2** para que ante cualquier cambio del código o problemas con el servidor, la aplicación se reinicie y siempre esté funcionando. Ante cualquier extensión o modificación de PM2 para un mejor uso de la app, se debe hacer en el lado del servidor.

Solamente los usuarios autorizados y con los permisos necesarios pueden modificar la configuración de PM2.

### Consideraciones lado Servidor

Tener en consideración que el servidor está ambientado solamente con NVM, Node v22.x y con PM2. Cualquier tecnología que se vaya a ocupar verificar que exista en el servidor sin errores con su correspondiente versión.

PM2 es un administrador para las aplicaciones SSR, ideal para el caso de pydaydotcl.

Desde github para ejecutar comando en el servidor, se debe verificar los permisos respectivos primero.

### Documentación para saber más
- [Github actions secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
- [Github actions general](https://docs.github.com/en/actions)
- [Github actions variables](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/store-information-in-variables)

### Para más información u observaciones.

Contactar con miembros del voluntariado Python Chile, específicamente con el equipo de desarrollo.

**contacto@pythonchile.cl**