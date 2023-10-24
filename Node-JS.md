
![image](https://github.com/CodeSystem2022/CodeBaires_CuartoSemestre/assets/77170481/f93676fe-b135-45a3-887e-d2cda25448ff)


## **_Node.js es un entorno de tiempo de ejecución de JavaScript que se utiliza para crear aplicaciones escalables del lado del servidor y de red a través de servidores privados virtuales. Ofrece operaciones de entrada/salida (E/S) no bloqueantes y está construido según una arquitectura asincrónica basada en eventos para ayudar a los desarrolladores a crear diversos proyectos de forma eficiente y sencilla._**

## ¿Qué es NodeJS?
Node.js es un entorno de ejecución de un solo hilo y multiplataforma basado en el motor V8 de JavaScript de Google Chrome. Es un software de código abierto para construir aplicaciones de red escalables y en tiempo real.

### ¿Cómo funciona Node.js?
En comparación con otra plataforma, Node.js tiene un flujo de trabajo particular. Funciona como un único proceso, lo que significa que no crea un nuevo hilo para cada petición. Un hilo es un conjunto de instrucciones que debe realizar el servidor.
Node.js emplea operaciones de E/S no bloqueantes: cuando un cliente envía una solicitud al servidor web, el bucle de eventos de un solo hilo la recoge y la envía a un worker thread (hilo trabajador) para su procesamiento.
En lugar de bloquear el hilo y desperdiciar recursos de la CPU esperando una respuesta, Node.js continuará trabajando en la siguiente tarea. De esta manera, puede manejar una cantidad masiva de peticiones simultáneas.
Dicho esto, Node.js no es adecuado para tareas que requieran un uso intensivo de la CPU, ya que podrían impedir que el hilo principal maneje otras peticiones, bloqueándolo efectivamente.

![image](https://github.com/CodeSystem2022/CodeBaires_CuartoSemestre/assets/77170481/181083cd-0542-41c9-a345-8baee763d0da)

### Casos de uso de Node.js
Node.js es una buena solución para realizar tareas intensivas de datos o análisis en tiempo real, ya que tiene una arquitectura asincrónica y características de E/S sin bloqueo. Algunos casos de uso populares incluyen:
* **_Chat en tiempo real:_** Node.js puede trabajar con programas de uso intensivo de datos, como las aplicaciones de chat, ya que maneja las tareas de E/S con eficacia. Utiliza tecnología push sobre sockets web, lo que permite la comunicación bidireccional entre servidores y clientes. Como resultado, el servidor no necesita mantener hilos separados para cada conexión abierta debido a la arquitectura asincrónica de un solo hilo de Node.js.

* **_Streaming de datos:_** Node.js tiene módulos incorporados que soportan el flujo de datos, lo que permite la creación de flujos de lectura y escritura. Node.js ayudará a poner en cola los datos y distribuirlos de forma asincrónica sin bloqueos ni interrupciones. Es una buena opción para las empresas que cuentan con funciones de streaming que pueden procesar archivos mientras se cargan.

* **_Proxies del lado del servidor:_** Node.js puede gestionar una cantidad masiva de conexiones simultáneas utilizando un enfoque de no bloqueo. Puede emplearse como un eficaz proxy del lado del servidor que recoge datos de varios recursos de terceros. En algunos casos, Node.js se utiliza para construir aplicaciones del lado del cliente para gestionar activos y hacer proxies y stubs de solicitudes de API.
Tableros de control del sistema. Gracias a la función de bucle de eventos de Node.js, puedes crear un panel de control basado en la web para comprobar el estado de cualquier servicio de forma asincrónica. Todo ello se puede informar en directo y en tiempo real de los estados de los servicios tanto internos como públicos.

* **_API REST:_** Node.js cuenta con una serie de paquetes como Express.js y Koa.js que se pueden utilizar para construir aplicaciones web. Puede acelerar el proceso de integración de la API y ser la base de una API REST ligera y rápida.
Aplicaciones de una sola página (SPA). Las SPAs enteras se cargan en una sola página para una experiencia similar a la de una aplicación de escritorio. 

Como Node.js puede manejar llamadas asincrónicas de manera eficiente entre las operaciones pesadas de E/S, permite que las SPA tengan actualizaciones de datos sin refrescar la página.
También es importante tener en cuenta que Node.js soporta tanto el desarrollo de frontend como de backend. Estas son las razones por las que funciona para ambos:

* **_Código reutilizable:_** Se pueden reutilizar múltiples componentes de Node.js tanto para el backend como para el frontend.

* **_Alta eficiencia:_** El uso de Node.js puede reducir el cambio de contexto entre múltiples lenguajes de programación.