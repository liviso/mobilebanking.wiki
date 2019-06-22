1.- API
https://api-webinar.herokuapp.com/swagger-ui.html

2.- Agregar a gradle las siguientes librerias:

``` java
implementation 'com.android.support:cardview-v7:28.0.0'
implementation 'com.android.support:recyclerview-v7:28.0.0'
```

3.- Crear un RecyclerView dentro de ClientActivity
 ```java
<?xml version="1.0" encoding="utf-8"?>
<android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:layout_behavior="@string/appbar_scrolling_view_behavior"
    tools:context=".activities.ClientActivity"
    tools:showIn="@layout/activity_clients">
    
    <android.support.v7.widget.RecyclerView
        android:id="@+id/recyclerView"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
    
</android.support.constraint.ConstraintLayout>
```

4.- Crear un nuevo "Layout Resource File" 

```java
<?xml version="1.0" encoding="utf-8"?>
<android.support.constraint.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android" android:layout_width="match_parent"
    android:layout_height="match_parent">

    <android.support.v7.widget.CardView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_margin="5dp">

        <RelativeLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:padding="8dp">

            <TextView
                android:id="@+id/clientName"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginStart="5dp"
                android:text="@string/olivia_castillo_mendoza"
                android:textStyle="bold"
                android:textColor="#000000" />

            <TextView
                android:id="@+id/clientAge"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginStart="5dp"
                android:text="@string/_24"
                android:layout_below="@id/clientName"
                android:textColor="#000000" />

            <TextView
                android:id="@+id/clientGender"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginStart="5dp"
                android:text="@string/femenino"
                android:layout_below="@id/clientAge"
                android:textColor="#000000" />

           </RelativeLayout>
    </android.support.v7.widget.CardView>

</android.support.constraint.ConstraintLayout>
```

5.- Crear el modelo de la clase Cliente
```java
public class ClientResponse {

    @SerializedName("apellidos")
    @Expose
    private String apellidos;
    @SerializedName("edad")
    @Expose
    private Integer edad;
    @SerializedName("id")
    @Expose
    private Integer id;
    @SerializedName("nombre")
    @Expose
    private String nombre;
    @SerializedName("sexo")
    @Expose
    private String sexo;
}
```
6.- Para administrar y mostrar los datos de nuestro RecyclerView necesitamos una clase que extienda RecyclerView.Adapter. Dentro de esta clase necesitamos RecyclerView.ViewHolder.

RecyclerView.ViewHolder representa las vistas de nuestro RecyclerView y RecyclerView.Adapter representa los datos que se mostrarán con el ViewHolder.

Tenemos 3 métodos dentro de RecyclerView.Adapter que necesitamos.

* RecyclerView.ViewHolder onCreateViewHolder (ViewGroup parent, int viewType): Este método devuelve una nueva instancia de nuestro ViewHolder.
* void onBindViewHolder (ProductViewHolder holder, int position): Este método une los datos al titular de la vista.
* int getItemCount () : Esto devuelve el tamaño de la lista.

Crear una nueva clase "ClientAdapter" en el paquete de adapters.
```java
package com.certificatic.mobilebanking.adapters;

import android.support.annotation.NonNull;
import android.support.v7.widget.RecyclerView;
import android.view.View;
import android.view.ViewGroup;
import android.widget.TextView;

import com.certificatic.mobilebanking.R;

public class ClientAdapter  extends RecyclerView.Adapter<ClientAdapter.ClientViewHolder>{
    @NonNull
    @Override
    public ClientAdapter.ClientViewHolder onCreateViewHolder(@NonNull ViewGroup viewGroup, int i) {
        return null;
    }

    @Override
    public void onBindViewHolder(@NonNull ClientAdapter.ClientViewHolder productViewHolder, int i) {

    }

    @Override
    public int getItemCount() {
        return 0;
    }

    class ClientViewHolder extends RecyclerView.ViewHolder {

        TextView clientNameTv, clientAgeTv, clienteGenderTx;

        public ClientViewHolder(@NonNull View itemView) {
            super(itemView);
            clientNameTv= itemView.findViewById(R.id.clientName);
            clientAgeTv= itemView.findViewById(R.id.clientAge);
            clienteGenderTx= itemView.findViewById(R.id.clientGender);
        }
    }
}

```

7.- Recuperar los valores respecto a la posición 

```java
public class ClientAdapter  extends RecyclerView.Adapter<ClientAdapter.ClientViewHolder>{

    private List<ClientResponse> clients;
    private Context context;

    public ClientAdapter(Context ctx, List<ClientResponse> clients){
        this.clients=clients;
        this.context=ctx;
    }
    @NonNull
    @Override
    public ClientAdapter.ClientViewHolder onCreateViewHolder(@NonNull ViewGroup viewGroup, int i) {
        LayoutInflater inflater = LayoutInflater.from(context);
        View view = inflater.inflate(R.layout.layout_clients, null);
        return new ClientViewHolder(view);
    }

    @Override
    public void onBindViewHolder(@NonNull ClientAdapter.ClientViewHolder holder, int position) {
        ClientResponse client= clients.get(position);
        holder.clientNameTv.setText(client.getNombre());
        holder.clientAgeTv.setText(client.getEdad());
        holder.clienteGenderTx.setText(client.getSexo().toString());
    }

    @Override
    public int getItemCount() {
        return clients.size();
    }
}
```

8.- Crear el ClientService
```java
public interface ClientService {

    @GET("/api/v1/cliente")
    Call  <List<ClientResponse>> getClients();
}
```
9.- Crear el  CustomerClient
```java
package com.certificatic.mobilebanking.retrofit;

import com.certificatic.mobilebanking.common.Constants;

import retrofit2.Retrofit;
import retrofit2.converter.gson.GsonConverterFactory;

public class CustomerClient {
    private static CustomerClient instance = null;

    private ClientService clientService;
    private Retrofit retrofit;

    public CustomerClient() {
        retrofit = new Retrofit.Builder()
                .baseUrl(Constants.API_CLIENT_URL)
                .addConverterFactory(GsonConverterFactory.create())
                .build();

        clientService = retrofit.create(ClientService.class);
    }

    public static CustomerClient getInstance() {
        if (instance == null) {
            instance = new CustomerClient();
        }
        return instance;
    }

    public ClientService getclientService() {
        return clientService;
    }
}

```

10.- Realizar la llamada de nuestro servicio en ClientActivity
```java
package com.certificatic.mobilebanking.activities;

import android.os.Bundle;
import android.support.design.widget.FloatingActionButton;
import android.support.design.widget.Snackbar;
import android.support.v7.app.AppCompatActivity;
import android.support.v7.widget.LinearLayoutManager;
import android.support.v7.widget.RecyclerView;
import android.support.v7.widget.Toolbar;
import android.view.View;
import android.widget.Toast;

import com.certificatic.mobilebanking.R;
import com.certificatic.mobilebanking.adapters.ClientAdapter;
import com.certificatic.mobilebanking.retrofit.ClientService;
import com.certificatic.mobilebanking.retrofit.CustomerClient;
import com.certificatic.mobilebanking.retrofit.response.ClientResponse;

import java.util.List;

import retrofit2.Call;
import retrofit2.Callback;
import retrofit2.Response;

public class ClientActivity extends AppCompatActivity {

    RecyclerView recyclerView;
    ClientService clientService;
    CustomerClient customerClient;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_clients);
        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);

        FloatingActionButton fab = (FloatingActionButton) findViewById(R.id.fab);
        fab.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Snackbar.make(view, "Replace with your own action", Snackbar.LENGTH_LONG)
                        .setAction("Action", null).show();
            }
        });

        init();
        retrieveClients();
    }

    private void init(){
        recyclerView = (RecyclerView) findViewById(R.id.recyclerView);
        recyclerView.setLayoutManager(new LinearLayoutManager(this));
        customerClient= CustomerClient.getInstance();
        clientService= customerClient.getclientService();
    }

    private void retrieveClients(){
        Call<List<ClientResponse>> call= clientService.getClients();
        call.enqueue(new Callback<List<ClientResponse>>() {
            @Override
            public void onResponse(Call<List<ClientResponse>> call, Response<List<ClientResponse>> response) {
                if(response.isSuccessful()){
                    if(response.raw().body()!=null){

                        List<ClientResponse> clients= (List<ClientResponse>) response.body();
                        ClientAdapter clientAdapter= new ClientAdapter(ClientActivity.this, clients);
                        recyclerView.setAdapter(clientAdapter);
                    }else{
                        Toast.makeText(ClientActivity.this, "No hay datos", Toast.LENGTH_SHORT).show();
                    }

                }else{
                    Toast.makeText(ClientActivity.this, "Error. Intente más tarde", Toast.LENGTH_SHORT).show();
                }
            }

            @Override
            public void onFailure(Call<List<ClientResponse>> call, Throwable t) {
                Toast.makeText(ClientActivity.this, "Error. Intente más tarde", Toast.LENGTH_SHORT).show();

            }
        });
    }

}

```

11.- Ahora necesitamos eliminar las Cards ¿Qué necesitamos hacer?

12.- Agregar un Vector Asset para el icono de eliminar.

13.- Remover el item desde el ClientAdapter

``` java
 holder.removeItem.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
            clients.remove(position);
                notifyDataSetChanged();
            }
        });
```
