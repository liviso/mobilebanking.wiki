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
6.- Para visualizar los datos, necesitamos crear una clase que extienda de RecyclerView.Adapter.
RecyclerView.ViewHolder representa la vista de nuestro RecyclerView
RecyclerView.Adapter representa los datos que se mostrarán en el ViewHolder

Existen 3 métodos en RecyclerView.Adapter
* RecyclerView.ViewHolder onCreateViewHolder(ViewGroup parent, int viewType)
* void onBindViewHolder(ProductViewHolder holder, int position)
* int getItemCount()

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
        holder.clienteGenderTx.setText(client.getSexo());
    }

    @Override
    public int getItemCount() {
        return clients.size();
    }
}
```