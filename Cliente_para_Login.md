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

`package com.certificatic.mobilebanking.model;

import com.google.gson.annotations.Expose;
import com.google.gson.annotations.SerializedName;

public class User {

    @SerializedName("lastName")
    @Expose
    private String lastName;
    @SerializedName("name")
    @Expose
    private String name;
    @SerializedName("password")
    @Expose
    private String password;
    @SerializedName("rol")
    @Expose
    private String rol;
    @SerializedName("userId")
    @Expose
    private String userId;

    /**
     * No args constructor for use in serialization
     *
     */
    public User() {
    }

    /**
     *
     * @param lastName
     * @param userId
     * @param name
     * @param rol
     * @param password
     */
    public User(String lastName, String name, String password, String rol, String userId) {
        super();
        this.lastName = lastName;
        this.name = name;
        this.password = password;
        this.rol = rol;
        this.userId = userId;
    }

    public String getLastName() {
        return lastName;
    }

    public void setLastName(String lastName) {
        this.lastName = lastName;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public String getRol() {
        return rol;
    }

    public void setRol(String rol) {
        this.rol = rol;
    }

    public String getUserId() {
        return userId;
    }

    public void setUserId(String userId) {
        this.userId = userId;
    }

}`




![](https://snag.gy/ClZ9Jd.jpg)

5.- Generar el POJO a partir del json de respuesta de login


