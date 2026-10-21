### **Consulta 01 - Entornos de virtualización y Docker**

**Estudiante**: Ariana Celi

**Desarrollo:**

1.  ### **¿Qué es la virtualización en informática?**

La virtualización en informatica consiste en usar un software para crear varias computadoras virtuales dentro de una sola máquina física real. **Esto ayuda a aprovechar al máximo el hardware**, ya que el procesador, la memoria y el almacenamiento se distribuyen en diferentes máquinas virtuales. Cada una de estas máquinas tiene su propio sistema operativo y trabaja de forma independiente. Hoy en software e infraestructura, esto es clave para la computación en la nube **(usada por gigantes como Microsoft Azure o AWS).** Gracias a esto, las empresas pueden ahorrar dinero, ya que solo pagan por los recursos informáticos que usan en el momento y pueden pedir más potencia de manera fácil y barata conforme la van necesitando.

2. ### **¿Qué es Docker y para qué sirve?**

Docker es una plataforma de código abierto que permite crear, ejecutar y compartir aplicaciones dentro de contenedores. Sirve para empaquetar un programa junto con todo lo que necesita para funcionar **(librerías, configuraciones, dependencias)**, de modo que se ejecute igual en cualquier computador. Así se evita el típico problema de “en mi computadora sí funciona, pero en la tuya no”. Además, facilita el desarrollo, las pruebas y el despliegue de aplicaciones de forma rápida.

3. ### **¿Qué es un contenedor en Docker?**

Un contenedor es un entorno aislado y ligero donde se ejecuta una aplicación con todo lo que necesita. Se crea a partir de una imagen, que funciona como una plantilla de solo lectura con las instrucciones del programa. A diferencia de una máquina virtual, el contenedor no incluye un sistema operativo completo, sino que comparte el núcleo (kernel) del sistema operativo del equipo anfitrión. Por eso es más liviano, arranca en segundos y consume menos recursos.

4. ### **¿En qué situaciones se utiliza Docker?**

## **Docker se utiliza principalmente en estos casos:**

* **Desarrollo de software:** para que todo el equipo trabaje con el mismo entorno.

* **Pruebas:** para probar aplicaciones sin instalar muchos programas en el computador.

* **Despliegue de aplicaciones:** para subir un programa a un servidor o a la nube sin problemas de compatibilidad.

*  **Microservicios:** para dividir una aplicación grande en partes pequeñas que funcionan por separado.

* **Aprendizaje:** para practicar con bases de datos, servidores web o distintos lenguajes sin complicar la instalación en el equipo.

##  **Referencias:**
https://www.ibm.com/mx-es/think/topics/virtualization

https://www.redhat.com/es/topics/containers/what-is-docker

https://www.oracle.com/se/cloud/cloud-native/container-registry/what-is-docker/

https://aws.amazon.com/es/docker/

<img width="1024" height="266" alt="image" src="https://github.com/user-attachments/assets/0d907384-353c-45d0-a9ee-1a888871bfff" />



