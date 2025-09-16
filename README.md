# Solución Ejercicio 1: Docker compose y redes

**Autor:** Cristian Javier Gómez Pérez  
**Código:** 202310427  

---


1. A continuacion se muestra la peticion POST a la primera version de la API sin definir una red, donde se evidencia que el endpoint trabaja correctamente, adicional se muestran los logs del contenedor

![Prueba 1](Punto2/Prueba1.png)

2. En la siguiente imagen se muestra la peticion GET desde el navegador, donde se evidencia que hay un error al intentar acceder al endpoint, ya que como no se especifico una red en el archivo docker-compose.yml para que se pudieran comunicar el backend y la BD, no se pudo acceder a los datos.

![Prueba 2](Punto2/Prueba2.png)

3. A continuacion se muestra que los contenedores se volvieron a correr con el cambio sugerido en el docker-compose, anadiendo una red definida, para luego acceder a la peticion de POST y ver los logs del contenedor.

![Prueba 3](Punto3/Prueba2.png)

4. Por ultimo, se muestra la peticion GET del navegador, donde esta mostrando la informacion de la base de datos, ya que al anadir una red para que se puedan comunicar el backend y la BD, el backend se pudo conectar correctamente a la BD y obtener la informacion solicitada.

![Prueba 4](Punto3/Prueba1.png)

5. En conclusion la red mas practica para proyectos distribuidos es la red user-defined, ya que en una red definida por el usuario los contenedores pueden comunicarse usando directamente el nombre del servicio, mientras que con la red por defecto, la comunicacion entre contenedores depende exclusivamente del IP de cada contenedor, lo que lo hace mas propenso a errores en el caso de que una IP cambie.