Minimal icon set. Work in progress...

==========

## Requisitos para desarrollar

Antes de iniciar debes tener previamente instalados:

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) (versión 4 o superior)

## Instalación

En una carpeta vacía de tu equipo escribe el siguiente comando en la terminal:

```
$ git clone https://github.com/swanix/icons.git
```

Cuando se termine de clonar el proyecto escribe el comando:

```
$ npm install
```
Este comando instalará las dependencias de Node.js especificadas en el archivo `package.json` (en esencia se trata de [Gulp.js](http://gulpjs.com/) y una serie de plugins necesarios para automatizar algunas tareas de desarrollo).

Las dependencias se instalan en la carpeta `node_modules` (creada automáticamente con el comando `npm install`) y luego de instaladas podemos utilizar Gulp para ver nuestra página de inicio con:
