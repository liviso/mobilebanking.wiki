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

6.- Definición del servicio de Login con Retrofit

``` java
package com.certificatic.mobilebanking.retrofit;

import com.certificatic.mobilebanking.model.RequestLogin;
import com.certificatic.mobilebanking.model.User;

import retrofit2.Call;
import retrofit2.http.Body;
import retrofit2.http.POST;

public interface LoginService {

    @POST("/api/v1/login")
    Call<User>doLogin(@Body RequestLogin requestLogin);
}
```

7.- Creación de Singleton para la conexión con Retrofit

``` java
package com.certificatic.mobilebanking.retrofit;

import com.certificatic.mobilebanking.common.Constants;

import retrofit2.Retrofit;
import retrofit2.converter.gson.GsonConverterFactory;

public class LoginClient {
    private static LoginClient instance = null;

    private LoginService loginService;
    private Retrofit retrofit;

    public LoginClient() {
        retrofit = new Retrofit.Builder()
                .baseUrl(Constants.API_LOGIN_BASE_URL)
                .addConverterFactory(GsonConverterFactory.create())
                .build();

        loginService = retrofit.create(LoginService.class);
    }

    public static LoginClient getInstance() {
        if (instance == null) {
            instance = new LoginClient();
        }
        return instance;
    }

    public LoginService getLoginService() {
        return loginService;
    }

}

```

8.- Create the GlobalContext class

``` java
package com.certificatic.mobilebanking.common;

import android.app.Application;
import android.content.Context;

public class GlobalContext extends Application{

    private static GlobalContext instance;

    public static GlobalContext getInstance(){
        return instance;
    }

    public static Context getContext(){
        return instance;
    }

    @Override
    public void onCreate() {
        instance=this;
        super.onCreate();
    }
}

```

Add GlobalContext in AndroidManifest.xml

9.- 