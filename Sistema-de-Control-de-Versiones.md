[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Sistema de Control de Versiones](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Sistema-de-Control-de-Versiones)
<span style="float: right">
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &emsp; &emsp; &emsp; &emsp;   &nbsp; <a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>

Un sistema de control de versiones (o VCS, por sus siglas en inglés), también conocido como sistema de control de revisiones o de fuentes, es una herramienta de software que monitoriza y gestiona cambios en un sistema de archivos. Asimismo, un VCS ofrece herramientas de colaboración para compartir e integrar dichos cambios en otros usuarios del VCS. Al operar al nivel del sistema de archivos, un VCS monitorizará las acciones de adición, eliminación y modificación aplicadas a archivos y directorios. Un repositorio es un término del VCS que describe cuando un VCS está monitorizando un sistema de archivos. En el alcance los archivos individuales de códigos fuente, un VCS monitorizará las adiciones, eliminaciones y modificaciones de las líneas de texto que contiene ese archivo.
VCS es una valiosa herramienta con numerosos beneficios para un flujo de trabajo de equipos de software de colaboración. Cualquier proyecto de software que tiene más de un desarrollador manteniendo archivos de código fuente debe, sin duda, usar un VCS. Además, los proyectos mantenidos por una sola persona se beneficiarán enormemente del uso de un VCS. Se puede decir que no hay una razón válida para privarse del uso de un VCS en cualquier proyecto moderno de desarrollo de software.

<img src="">

## Control de Versiones Centralizado

Estos sistemas (como `CVS`, `Subversion` y `Perforce`) tienen un único servidor que contiene todos los archivos versionados y una cantidad de clientes que revisan archivos desde ese lugar central. Durante muchos años, este ha sido el estándar para el control de versiones.

Esta configuración ofrece muchas ventajas, especialmente sobre los `VCS` locales. Por ejemplo, todos saben hasta cierto punto lo que hacen los demás en el proyecto. Los administradores tienen un control detallado sobre quién puede hacer qué, y es mucho más fácil administrar un `CVCS` que tratar con bases de datos locales en cada cliente.
Sin embargo, esta configuración también tiene algunas desventajas serias. El más obvio es el único punto de falla que representa el servidor centralizado. Si ese servidor deja de funcionar durante una hora, durante esa hora nadie podrá colaborar o guardar cambios versionados en cualquier cosa en la que estén trabajando. Si el disco duro en el que se encuentra la base de datos central se corrompe y no se han guardado las copias de seguridad adecuadas, perderá absolutamente todo: todo el historial del proyecto, excepto las instantáneas que la gente tenga en sus máquinas locales. Los sistemas VCS locales sufren este mismo problema: siempre que tenga el historial completo del proyecto en un solo lugar, corre el riesgo de perderlo todo.

## Control de Versiones Distribuido

El control de versiones distribuido toma un enfoque entre iguales `(peer-to-peer)`, opuesto al enfoque de cliente-servidor de los sistemas centralizados. En lugar de un único repositorio central en el cual los clientes se sincronizan, la copia local del código base de cada peer es un repositorio completo. El control de versiones distribuido sincroniza los repositorios intercambiando ajustes (conjuntos de cambios) entre iguales. Esto establece algunas diferencias importantes en comparación a un sistema centralizado:

* No existe una copia de referencia del código base por defecto; solo copias de trabajo.
* Operaciones comunes (como commits, visualización del historial, y revertir cambios) son rápidas, porque no existe necesidad de comunicación con un servidor central.
* La comunicación con el servidor sólo es necesaria cuando se comparten cambios entre iguales `(peers)`.
* Cada copia de trabajo funciona efectivamente como una copia de seguridad remota del codebase y de su historial de cambios, protegiéndolo de la pérdida de datos.

Otras diferencias incluyen:

* Múltiples repositorios “centrales”.
* El código discrepante de los repositorios es fusionado sobre la base de una red de confianza. Por ejemplo, el histórico de méritos o calidad de cambios.
/ Numerosos modelos de desarrollo diferentes son posibles, como el desarrollo/lanzamiento de ramas de un modelo Comandante/Teniente, permitiendo la delegación eficiente del desarrollo de tópicos in proyectos de gran tamaño. Los tenientes son proyectos miembro que tienen la capacidad de decidir de forma dinámica qué ramas unificar (fusionar).
* La red no está involucrada en operaciones comunes.
* Un conjunto separado de operaciones de sincronización están disponibles para confirmar o recibir cambios con repositorios remotos.

Los propulsores del control de versiones distribuido señalan numerosas ventajas de los sistemas de control de versiones distribuido sobre el modelo centralizado tradicional:

* Permite a los usuarios trabajar de forma productiva cuando no están conectados a la red.
* Realiza las operaciones más rápido.
* Permite la participación en proyectos sin requerir permiso de las autoridades, y por lo tanto fomenta la cultura de la meritocracia.
* Permite el trabajo en forma privada, de modo que los usuarios pueden utilizar sus cambios incluso en iteraciones intermedias que no quieren publicar.
* Evita confiar en una única máquina física como único punto de fallas.
* Permite el control centralizado de las versiones de lanzamiento del proyecto.
* En proyectos de software FLOSS es mucho más fácil crear una bifurcación del proyecto desde un proyecto que está detenido por los conflictos de liderazgo o desacuerdos en el diseño.

*Joel Spolsky*, autor dedicado al Desarrollo de Software y dueño de un sistema de control de versiones distribuido, describe el control de versiones distribuido como `“posiblemente el más grande avance en tecnologías de desarrollo de software en (los últimos) diez años”.`
Una desventaja es que la clonación inicial de un repositorio es más lenta comparada a la centralizada, porque todas las ramas y el historial de revisiones son copiados.

Esto puede ser significativo si la velocidad de acceso es lenta y el tamaño del repositorio es lo suficientemente grande. Por ejemplo, el tamaño del repositorio git clonado (todo el historial, ramas, etiquetas, etc.) del kernel de Linux es aproximadamente el tamaño del HEAD comprobado descomprimido, mientras la comprobación (checkout) equivalente de una única rama en una comprobación centralizada sería del tamaño comprimido del HEAD (exceptuando todo el historial, ramas, etiquetas, etc.). Otro problema del control de versiones distribuido es la cantidad de mecanismos de bloqueo que son parte de DVCS más centralizados y ocupan aún un rol importante cuando se trata de archivos binarios no fusionables como activos gráficos (graphic assets).
A continuación, tenemos una descripción general y una comparación de las opciones populares de `VCS`.

**Conclusiones**

Para la selección de un sistema de control de versiones, ya sea Centralizado ó Distribuido, dependerá de los recursos (económicos, hardware y de personal) con que cuente el grupo de desarrollo, ademas de la experiencia en el uso de este tipo de herramientas, así como también la complejidad en su uso, son factores que inciden en la selección. 
Pero sin lugar a dudas es de valiosa cuantía su uso en entornos de desarrollo, por que permite llevar un registro histórico de la evolución de los diversos desarrollos de software de un proyecto.