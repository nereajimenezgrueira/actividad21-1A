# Ejercicio 1B de la Actividad 2.1 del módulo de Implantación de Aplicaciones Web
## En este documento Markdown se documentan los pasos del ejercicio 1B: Blog Jekyll en un AWS Bucket S3.

Antes de realizar nada en el ejercicio, lo más adecuado será hacer una copia de seguridad del archivo config.yml. De ese modo, se tienen dos ficheros para modificar: El de GitHub Pages, y el que se desplegará en el bucket S3.
Para hacerlo, se ejecuta el comando _cp_ seguido del nombre original del fichero y el nombre que llevará la copia.
```
cp _config.yml _config-aws.yml
```
Una vez realizada la copia del fichero, se modifica el primero para dejar la baseurl vacía y que la url apunte al bucket S3.  
El fichero debe quedar de la siguiente manera:
```
title: Apuntes de IAW
author: Nerea Jimenez
email: njimenezg02@educantabria.es
description: >- # this means to ignore newlines until "baseurl:"
  Blog de prácticas del módulo Implantación de Aplicaciones Web:
  servidores web, contenedores y despliegue.
lang: es
timezone: Europe/Madrid
baseurl: "" # the subpath of your site, e.g. /blog
url: "http://NOMBRE-BUCKET.s3-website-REGION.amazonaws.com" # the base hostname & protocol for your site, e.g. http://example.com
twitter_username: nereajimenezgrueira
github_username:  nereajimenezgrueira

# Build settings
theme: minima
plugins:
  - jekyll-feed
```  

Hecho todo eso, se compila el sitio con 
```
bundle exec jekyll build
```
Se comprueba que _site/index.html y _site/404.html:
```
ls _site/index.html _site/404.html
```
-------------------------
-------------------------
-------------------------
El siguiente paso será crear y configurar el bucket en la consola de AWS.  
Para hacerlo, accedo a la interfaz gráfica del laboratorio y busco S3. Creo un nuevo bucket y le pongo el nombre ejercicio1b. La región es us-east-1.  
A dicho bucket le asigno el nombre **iaw-actividad21-1b-jimeneznerea**. Para los permisos, le desactivo el "Bloquear todo el acceso público".  

Seguidamento, debo activar el alojamiento del sitio web estático. Para ello, me dirijo a las Propiedades del Bucket y después a _Alojamiento de sitios web estáticos". Lo habilito y le agrego los ficheros index.html y el html de error 404.html, que están almacenados en la carpeta _site.  

La política del Bucket debe ser actualizada para que, al acceder a él, no aparezca un error 403 Forbidden. Esta política es la regla que permite el permiso de lectura para todas las personas que accedan a él.  
La política queda de la siguiente manera:
```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "LecturaPublica",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::iaw-actividad21-1b-jimeneznerea/*"
  }]
}
```

Finalmente, accedo a la URL del Bucket que aparece al final del todo en Propiedades y compruebo que el sitio se ha desplegado correctamente.




