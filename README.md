# practica-3.1-rehecha

Se crea el archivo .gitignore, indicando dentro de este que ignore el archivo .env (en otras palabras, .env no se verá en este repositorio).
![gitignore](images/gitignore.png)

Se crea una nueva instancia, esta vez de tipo t2.small (porque t3.micro y t2.micro solo tienen un 1 GB de RAM, RAM que sería más que insuficiente para levantar 4 
contenedores simultáneos, para ser exactos MySQL 9.1, PrestaShop 8, phpMyAdmin y https-portal; t2.small garantiza una mayor fluidez) y de 20 GB (Ubuntu Server 
viene por defecto con solo 8 GB; entre el sistema operativo, el motor de Docker y las imágenes descargadas de MySQL, PrestaShop, phpMyAdmin y https-portal, sumando 
sus volúmenes de datos, haría que esos 8 GB se superaran, llenando el disco). 
![CreacionInstancia1](images/CreacionInstancia1.png)
![CreacionInstancia2](images/CreacionInstancia2.png)
![CreacionInstancia3](images/CreacionInstancia3.png)

De paso, se le asigna una IP elástica a la instancia:
![DireccionElastica](images/DireccionElastica.png)

Después, se crea un nuevo dominio en No-Ip, dentro de la sección de DDNS y Acceso Remoto (específicamente, en DNS Records).
![nuevoDominio](images/nuevoDominio.png)

NOTA: He tenido que eliminar un dominio que tuve que crear para otra práctica posterior a esta. Por si acaso, le he hecho una captura de pantalla: 
![dominioAnterior](images/dominioAnterior.png)

Se conecta la instancia a SSH.
![ssh](images/ssh.png)

Desde SSH, se instalan Docker y Docker Compose. Primero se usa sudo apt-get update, que sirve para actualizar la lista local de paquetes disponibles desde los 
repositorios de Ubuntu, haciendo que el sistema sepa cuál es la última versión disponible de cada programa.
![inst1](images/inst1.png)

Luego sudo apt-get install -y docker.io docker-compose-v2, que instala Docker (docker.io) y Docker Compose (docker-compose-v2).
![inst2](images/inst2.png)

También sudo usermod -aG docker $USER && newgrp docker. sudo usermod -aG docker $USER añade el usuario actual (ubuntu) al grupo del sistema llamado docker. Por 
defecto, Docker solo permite ser controlado por el usuario root (lo que obliga a escribir sudo delante de cada comando); al meternos en ese grupo, otorga permisos 
directos. Por otra parte, newgrp docker recarga los grupos de tu sesión actual en la terminal al instante para que el cambio surta efecto sin tener que cerrar la 
conexión SSH y volver a entrar.
Como puede verse en la captura, también se ha usado el comando docker --version && docker compose version para comprobar que todo ha salido bien.
![inst3](images/inst3.png)

Ahora, se clona el repositorio dentro de SSH.
![clon](images/clon.png)

De nuevo, se ha tenido que modificar el archivo conf para poder editar el repositorio desde SSH.
![correccion](images/correccion.png)

Y otra vez he tenido que usar git config --global user.name y git config --global user.email.
No merece la pena hacer captura de esto, porque he usado exactamente el mismo nombre de usuario y el mismo correo que en la práctica 1.2 rehecha.

Se ha creado el archivo .env. Por motivos de seguridad, la captura adjunta es del .env.example.
![env](images/env.png)

Se crea el archivo docker-compose.yml.
![dockerCompose1](images/dockerCompose1.png)

Se levantan los contenedores a modo de prueba con docker compose up -d.
![dockerCompose2](images/dockerCompose2.png)

Se revisan los logs de https-portal (con el comando docker compose logs -f https-portal) para ver cómo solicita el certificado de prueba a Let's Encrypt:
![dockerCompose3](images/dockerCompose3.png)

Dentro del docker-compose, en el apartado environment se cambia el STAGE, de: 
 environment:
      DOMAINS: "${DOMAIN} -> http://prestashop:80"
      STAGE: 'staging'
a :
  environment:
      DOMAINS: "${DOMAIN} -> http://prestashop:80"
      STAGE: 'production'
![dockerCompose4](images/dockerCompose4.png)

Se recrea https-portal para comprobar el cambio, con docker compose up -d (no sin antes "destruir" los contenedores de prueba con docker compose down):
![dockerCompose5](images/dockerCompose5.png)

De nuevo, se comprueban los logs de https-portal con docker compose logs -f https-portal:
![dockerCompose6](images/dockerCompose6.png)

Entrando en el enlace de mi dominio de No-Ip, se empieza con la instalación de PrestaShop, seleccionando el idioma:
![prestaShop1](images/prestaShop1.png)

Se aceptan los términos y condiciones indicados:
![prestaShop2](images/prestaShop2.png)

Se rellena la información sobre la tienda (la contraseña es #Popi0313):
![prestaShop3](images/prestaShop3.png)

Le damos a "Siguiente":
![prestaShop4](images/prestaShop4.png)

Se configura la conexión a la base de datos con los datos del .env (NOTA: se usa mysql como dirección del servidor de la base de datos porque en docker-compose.yml el servicio de base de datos se llama mysql: y está conectado a la misma red backend-network que prestashop):
![prestaShop5](images/prestaShop5.png)

Esperamos a que termine la instalación...:
![prestaShop6](images/prestaShop6.png)

...pero ocurre un error; ese 504 Gateway Time-out (nginx) ocurre porque Nginx (dentro del contenedor https-portal) tiene un tiempo máximo de espera por defecto de 60 segundos, y el paso "Creando tienda predeterminada e idiomas" de PrestaShop 8 tarda un poco más de 1 minuto en una instancia t2.small. Nginx corta la conexión pensando que PrestaShop se ha colgado, aunque PrestaShop seguía trabajando por detrás:
![prestaShop7](images/prestaShop7.png)

Se "destruye" el contenedor y se le levanta (otra vez, esta vez con docker compose down -v y docker compose up -d, porque ha ocurrido un error 500 al intentar arreglar el problema anteriormente descrito de una forma que no pienso detallar aquí porque destrozó el programa):
![prestaShop8](images/prestaShop8.png)

He tenido que rehacer TODOS los pasos anteriores. No he podido solucionar el error, y no sé cómo.
