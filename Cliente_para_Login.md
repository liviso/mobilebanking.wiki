### Instalación de Retrofit

https://square.github.io/retrofit/

1.- Agregar librería de retrofit a build.gradle

   ` implementation 'com.squareup.retrofit2:retrofit:2.6.0'`

2.- Para la conversion de la respuesta del servidor a objetos Java para gestionar las entidades de la API necesitamos agregar la librería GSON.

    https://github.com/google/gson

 ` dependencies {`
     `implementation 'com.google.code.gson:gson:2.8.5'`
  `}`

3.- Agregar la librería que nos permite utilizar GSON con Retrofit

 ` dependencies {`
     `implementation 'com.squareup.retrofit2:converter-gson:2.6.0'`
  `}`

https://developer.android.com/jetpack/docs/guide?hl=es-419

### Creación de POJO para el Login

https://logincurso.herokuapp.com/swagger-ui.html

4.- Generar el POJO a partir del json para el Login (http://www.jsonschema2pojo.org/)

`{
  "password": "string",
  "userId": "string"
}`

![](https://snag.gy/ClZ9Jd.jpg)

5.- Generar el POJO a partir del json de respuesta de login

6.- Definición del servicio de Retrofit

