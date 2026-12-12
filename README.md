# practica-3.1-rehecha

Se crea el archivo .gitignore, indicando dentro de este que ignore el archivo .env (en otras palabras, .env no se verá en este repositorio).
![gitignore](images/gitignore.png)

Se crea una nueva instancia, esta vez de tipo t2.small (porque t3.micro y t2.small solo tienen un 1 GB de RAM, RAM que sería más que insuficiente para levantar 4 contenedores simultáneos, para ser exactos MySQL 9.1, PrestaShop 8, phpMyAdmin y https-portal; t2.small garantiza una mayor fluidez) y de 20 GB (Ubuntu Server viene por defecto con solo 8 GB; entre el sistema operativo, el motor de Docker y las imágenes descargadas de MySQL, PrestaShop, phpMyAdmin y https-portal, sumando sus volúmenes de datos, haría que esos 8 GB se superaran, llenando el disco). 
![CreacionInstancia1](images/nuevaInstancia1.png)
![CreacionInstancia2](images/nuevaInstancia2.png)
![CreacionInstancia3](images/nuevaInstancia3.png)

De paso, se le asigna una IP elástica a la instancia:
![DireccionElastica](images/DireccionElastica.png)

Después, se crea un nuevo dominio en No-Ip, dentro de la sección de DDNS y Acceso Remoto (específicamente, en DNS Records).
![nuevoDominio](images/nuevoDominio.png)

NOTA: He tenido que eliminar un dominio que tuve que crear para otra práctica posterior a esta. Por si acaso, le he hecho una captura de pantalla: 
![dominioAnterior](images/dominioAnterior.png)

Se conecta la instancia a SSH.
![ssh](images/ssh.png)

Desde SSH, se instalan Docker y Docker Compose. Primero se usa sudo apt-get update, que sirve para actualizar la lista local de paquetes disponibles desde los repositorios de Ubuntu, haciendo que el sistema sepa cuál es la última versión disponible de cada programa.
![inst1](images/inst1.png)

Luego sudo apt-get install -y docker.io docker-compose-v2, que instala Docker (docker.io) y Docker Compose (docker-compose-v2).
![inst2](images/inst2.png)
