1.- Para eliminar a algún cliente del RecyclerView, es recomendable realizarlo desde ClientActivity con el objetivo de no mezclar lógica en nuestro ClientAdapter. ¿Cómo hacemos eso? 

2.- Es necesario crear una interface.
```java
package com.certificatic.mobilebanking.adapters;

public interface OnItemClicked
{
    void onItemClick(int position);
}
```
3.- Crear una referencia de la interface en ClientAdapter.
```java
private OnItemClicked onClick;

```

4.- En el método onBindViewHolder agregar el método onClick del ImageView removeItem.
```java
  holder.removeItem.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v)
            {
                onClick.onItemClick(position);
            }
        });

```

5.- Al final de la clase ClientAdapter, crear un método para asignar el ItemClick a la interface.
```java
public void setOnClick(OnItemClicked onClick)
    {
        this.onClick = onClick;
    }
```
6.- En ClientActivity tenemos que enlazar nuestro elemento itemClick con nuestro Adaptador.
```java
clientAdapter.setOnClick(ClientActivity.this);

```
7.- ClientActivity debe implementar la interface para recibir el valor de la posición del elemento, hacer override del método onItemClick(position).

```java 
public class ClientActivity extends AppCompatActivity implements OnItemClicked
````

8.- En el ClientService agregar el método abstracto para eliminar clientes.
```java 
public interface ClientService {

    @GET("/api/v1/cliente")
    Call  <List<Client>> getClients();

    @POST("/api/v1/cliente")
    Call <Client> addClient(@Body Client client);

    @DELETE("/api/v1/cliente/{id}")
    Call<Void> removeClient(@Path("id") Integer idClient);
}

```

9.- Realizar la llamada del servicio REST con Retrofit, si el código de respuesta es 200, se va a eliminar el elemento de la lista y nuestro adaptador se va actualizar.

```java
 @Override
    public void onItemClick(final int position)
    {

        Call<Void> call = clientService.removeClient(clients.get(position).getId());
        call.enqueue(new Callback<Void>() {
            @Override
            public void onResponse(Call<Void> call, Response<Void> response) {
                if(response.code() ==200){
                    Toast.makeText(ClientActivity.this, "El cliente se eliminó exitosamente.", Toast.LENGTH_SHORT).show();
                    clients.remove(position);
                    recyclerView.setAdapter(clientAdapter);
                }
            }

            @Override
            public void onFailure(Call<Void> call, Throwable t) {
                Toast.makeText(ClientActivity.this, "Error. Intente más tarde", Toast.LENGTH_SHORT).show();

            }
        });
    }
```