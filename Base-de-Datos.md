[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Base de Datos](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Base-de-Datos)
<span style="float: right">
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &emsp; &emsp; &emsp; &emsp;   &nbsp; <a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/BD1.png"  width="300" height="200" align="right" />


Es un almacenamiento de datos formalmente definido, controlado centralmente para intentar servir a múltiples y diferentes aplicaciones. La base de datos es una fuente de datos que son compartidos por numerosos usuarios para diversas aplicaciones.



Una base de datos constituye la representación abstracta de un problema del mundo real, así como los datos de información acerca del problema en cuestión. Se conocen también como banco de datos. La abreviatura de base de datos es DB que proviene de las palabras en inglés database
Las bases de datos electrónicas contienen información relacionada que se encuentra agrupada o estructurada en una computadora. La idea central de una base de datos es la organización. Siendo de gran utilidad para resguardar información valiosa y acceder a la misma de manera rápida y precisa.

## Bases de Datos Relacionales
<p align="center">
  <img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/BD4.png"/>
</p>


El modelo relacional, está basado en las relaciones lógicas entre los datos, este modelo organiza y representa a los datos en forma de tablas de dos dimensiones, consistente en filas y columnas de datos.

Este modelo surge como un intento de simplificar la estructura de las bases de datos, eliminando estructura padre/hijo del modelo jerárquico de la base de datos y en su lugar representar todos los datos en la base de datos como tablas conformada a su vez por renglones y columnas con valores de datos.
El objetivo del diseño de las bases de datos relacionales es la generación de un conjunto de esquemas relacionales que nos permita almacenar la información sin redundancias innecesarias, pero que también nos permita recuperar fácilmente esa información.

## Sistemas de gestión de bases de datos (SGBD)

Un sistema de gestión de bases de datos `(SGBD)` o DataBase Management System `(DBMS)` es una capa de software necesaria para crear, manipular y recuperar datos desde una base de datos. De acuerdo con McLeod y Miles, un SGBD es una herramienta de propósito general útil para estructurar, almacenar y controlar los datos ofreciendo interfaces de acceso a la base de datos. Tareas fundamentales que desempeñan estos sistemas hacen referencia a la seguridad de acceso a los datos, al mantenimiento de la integridad de los datos, a mecanismos de recuperación debidos a fallos físicos y lógicos, al control de concurrencia en el momento de acceder a los datos y a la eficiencia del sistema evaluada, generalmente, en términos del tiempo de respuesta a las consultas de los usuarios. Entre las funciones que ofrece al usuario un `SGBD` están la actualización, recuperación y almacenamiento de datos, el acceso al catálogo en el que se describen los datos almacenados, el soporte a transacciones, los servicios de control de concurrencia, recuperación y autorización, el soporte para comunicación de datos y servicios de integración y el soporte a la independencia de datos.
<p align="center">
<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/BD2.png"/>
</p>

## Conclusiones y/o Recomendaciones ##

De acuerdo a lo antes expuesto, es importante que ustedes amigos lectores, comprendan la importancia sobre la elección de un buen **DBMS** que se adapte a las necesidades de la aplicación a desarrollar, sin importar las dimensiones de este, puesto que lo más importante es garantizar la seguridad e integridad de los datos que va a procesar la aplicación, ademas que provea facilidad en el acceso a los datos, que se disponga de soporte en caso de fallas y que permita también una sencilla  administración del gestor.

También hay que tomar en cuenta que las ventajas que pueda brindar un DBMS en relación a su integración con áreas como el DataWarehouse y Data Mining por nombrar algunas, puesto que los datos que almacene puedan ser explotados a través de otras herramientas que le permitan a cualquier organización sacar al máximo el provecho de estos y que se conviertan en ventajas para el crecimiento de la empresa.