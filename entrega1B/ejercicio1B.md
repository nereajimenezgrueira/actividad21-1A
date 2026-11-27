# Ejercicio 1B de la Actividad 2.1 del módulo de Implantación de Aplicaciones Web
## En este documento Markdown se documentan los pasos del ejercicio 1B: Blog Jekyll en un AWS Bucket S3.

Antes de realizar nada en el ejercicio, lo más adecuado será hacer una copia de seguridad del archivo config.yml. De ese modo, se tienen dos ficheros para modificar: El de GitHub Pages, y el que se desplegará en el bucket S3.
Para hacerlo, se ejecuta el comando _cp_ seguido del nombre original del fichero y el nombre que llevará la copia.
```
cp _config.yml _config-github.yml
```
Una vez realizada la copia del fichero, se modifica el primero para dejar la baseurl vacía y que la url apunte al bucket S3.

