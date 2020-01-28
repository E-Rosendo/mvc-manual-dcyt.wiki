[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Gestores BD](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Comparación-de-Gestores-para-utilizar-con-la-Base-de-datos) » [Análisis FODA](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Analisis-Gestores-Db)
<span style="float: right">
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;   &nbsp; <a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>


# Análisis FODA para Gestores de Base de Datos

## PostgreSQL

| | **Fortalezas** | **Debilidades** |
|--|--|--|
**Análisis Interno** | <ul><li>Tiene 5 lenguajes procedurales</li><li>Es posible desarrollar tus propios tipos de datos</li><li>Licencia BSD</li><li>Soporta búsquedas de texto completo e índices</li><li>Instalación ilimitada y gratuita</li><li>Sistema multiplataforma</li><li>Gran escalabilidad</li><li>Se puede aprovechar su código fuente para compilarlo y adaptarlo a un hardware específico</li><li>Permite realizar configuraciones avanzadas que facilitan su administración</li></ul> | <ul><li>Es relativamente lento en inserciones y actualizaciones en bases de datos pequeñas</li><li>No tiene soporte oficial, por lo que al presentarse problemas en alguna BD o el gestor en sí se corre el riesgo de pérdida total de datos, por lo que requiere una correcta administración y resguardo de datos</li></ul>
| | **Oportunidades** | **Amenazas** |
**Análisis Externo** | <ul><li>Puede estar al alcance de más usuarios al ser gratuito</li><li>Rentabilidad en instalaciones a gran escala</li></ul> | <ul><li>El cese de uso por parte de usuarios que requieran más potencia (en cuanto a almacenaje, compresión y respaldo de datos)</li></ul>

## MySQL

| | **Fortalezas** | **Debilidades** |
|--|--|--|
**Análisis Interno** | <ul><li>Ofrece alto rendimiento y rapidez</li><li>Ofrece gran escalabilidad</li><li>Posibilidad de crear y configurar usuarios asignando a cada uno de ellos permisos diferentes</li><li>Sistema multiplataforma</li><li>Posibilidad de ejecutar conjuntos de instrucciones guardadas en ficheros externos a la base de datos</li><li>Facilidad de importación y exportación de datos, incluso de la base de datos completa</li><li>Agrupación de transacciones, reuniendo múltiples transacciones de varias conexiones para incrementar el número de transacciones por segundo</li><li>Cuenta con soporte a los socios comerciales y usuarios de la comunidad MySQL y da solución a los problemas encontrados por los usuarios a través de la empresa MySQL AB</li><li>No se necesita disponer de Hardware o Software de alto rendimiento para la ejecución del programa, por lo que es una excelente opción empresarial</li></ul>| <ul><li>Puede provocar problemas de integridad en entornos de alta concurrencia en la modificación de escritura en la BD</li><li>No es el más intuitivo de los programas que existen actualmente para todos los tipos de desarrollos</li></ul>
| | **Oportunidades** | **Amenazas** |
**Análisis Externo** | <ul><li>Ofrece amplias funcionalidades a través de las listas de correo, por lo que al dar soporte a desarrolladores, puede incrementar la operatividad de este gestor de base de datos</li><li>Su conectividad, velocidad y seguridad hacen de MySQL altamente apropiado para el acceso a bases de datos a través de aplicaciones web</li><li>Licencia dual, Pública general y comercial</li><li>Existen varias interfaces de programación de aplicaciones que permiten, a aplicaciones escritas en diversos lenguajes de programación, acceder a las bases de datos</li><li>Goza de gran popularidad y aceptación en el mercado, es uno de los más usados a nivel mundial en la actualidad</li></ul> | <ul><li>Alta competitividad e innovación</li></ul>

# Firebird

| | **Fortalezas** | **Debilidades** |
|--|--|--|
**Análisis Interno** | <ul><li>Ejecutable pequeño, con requerimientos de hardware bajos</li><li>Sistema multiplataforma</li><li>Pleno soporte del estándar SQL-92, tanto de sintaxis como de tipos de datos</li><li>Completo lenguaje para la escritura de disparadores y procedimientos almacenados denominado PSQL</li><li>Versión autoejecutable, sin instalación, excelente para la creación de catálogos en CD-ROM y para crear versiones de evaluación de algunas aplicaciones</li></ul> | <ul><li>Medianamente escalable</li><li>Solamente puede acceder a bases de datos de FireBird/interbase 6 con el dialecto 1 de SQL</li><li>Si alguna conexión de red o programa cliente tiene un problema puede dañar el archivo de datos, ya que lo está abriendo directamente</li></ul>
| | **Oportunidades** | **Amenazas** |
**Análisis Externo** | <ul><li>Actualmente, en nuestros equipos se está imponiendo el uso de las arquitecturas de 64 bits, ya que se están convirtiendo en la norma para los fabricantes y desarrolladores de todo tipo y entorno, es allí en donde Firebird pudiese encontrar una oportunidad; ya que tiene alta funcionalidad y peculiaridades resaltables en esta arquitectura, como gestión de memoria y creación de copias de seguridad</li></ul> | <ul><li>Alta competitividad e innovación</li></ul>

## Conclusiones y/o Recomendaciones ##

De acuerdo al análisis realizado a estos 3 SGBD, se pueden dar las siguientes conclusiones:

El que a simple vista ofrece mayores ventajas en cuanto rentabilidad, plataforma de instalación, administración y confiabilidad es PostgreSQL, a pesar que su principal desventaja, es que no posee un soporte como lo tienen los SGBD comerciales, existe bastante documentación en línea y completa como en el caso del site oficial, por lo que es un admin. de base de datos con experiencia en el uso de otro SGBD, puede fácilmente adaptarse e implementar las mismas tareas de administración que se realizan por ejemplo en ORACLE, tales como: Entonación de BD, recreación de índices, generación de respaldos automáticos, entre otras más.

Además con una correcta administración y generación de respaldos oportunos se puede garantizar la disponibilidad de la data en caso de fallos que implique la baja del SGBD (problemas en disco duro, corrupción de la BD). También permite una similitud en el lenguaje de programación PL/PGSQL con el usado en Oracle el PL/SQL, por lo que los desarrollos de Funciones y Stored Procedures son relativamente sencillos, es por ello que en particular fue seleccionado para desarrollar este manual, por supuesto la facilidad y experiencia que poseen los autores de esta propuesta de Metodología, permitió exponer la versatilidad en el uso de este SGBD en la aplicación del patrón MVC a través de las diversas programaciones de funciones, triggers y demás funcionalidades que son propias de PostgreSQL.

Finalmente, ante cualquier proyecto de desarrollo de software, la elección del SGBD la determinarán los requerimientos o naturaleza del proyecto y la experiencia que posean cada uno los integrantes del mismo. 

