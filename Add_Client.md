1.- Agregar un nuevo Layout Resource File "dialog_add_client.xml".
![](https://snag.gy/blVD6s.jpg)
```java
<?xml version="1.0" encoding="utf-8"?>
<android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <EditText
        android:id="@+id/nameEt"
        android:layout_width="228dp"
        android:layout_height="45dp"
        android:layout_marginEnd="8dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="12dp"
        android:hint="Nombre"
        app:layout_constraintEnd_toStartOf="@+id/guideline"
        app:layout_constraintHorizontal_bias="0.533"
        app:layout_constraintStart_toStartOf="@+id/guideline3"
        app:layout_constraintTop_toBottomOf="@+id/addClientTv" />


    <android.support.constraint.Guideline
        android:id="@+id/guideline"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        app:layout_constraintGuide_percent="0.9" />

    <android.support.constraint.Guideline
        android:id="@+id/guideline2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        app:layout_constraintGuide_begin="20dp" />

    <android.support.constraint.Guideline
        android:id="@+id/guideline3"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        app:layout_constraintGuide_percent="0.1" />

    <TextView
        android:id="@+id/addClientTv"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginEnd="8dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="16dp"
        android:text="Agregar Cliente"
        app:layout_constraintEnd_toStartOf="@+id/guideline"
        app:layout_constraintStart_toStartOf="@+id/guideline3"
        app:layout_constraintTop_toTopOf="parent" />

    <EditText
        android:id="@+id/lastNameEt"
        android:layout_width="226dp"
        android:layout_height="47dp"
        android:layout_marginEnd="8dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="12dp"
        android:hint="Apellidos"
        app:layout_constraintEnd_toStartOf="@+id/guideline"
        app:layout_constraintStart_toStartOf="@+id/guideline3"
        app:layout_constraintTop_toBottomOf="@+id/nameEt" />


    <EditText
        android:id="@+id/ageEt"
        android:layout_width="225dp"
        android:layout_height="44dp"
        android:layout_marginEnd="8dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="12dp"
        android:hint="Edad"
        app:layout_constraintEnd_toStartOf="@+id/guideline"
        app:layout_constraintHorizontal_bias="0.533"
        app:layout_constraintStart_toStartOf="@+id/guideline3"
        app:layout_constraintTop_toBottomOf="@+id/lastNameEt" />

    <RadioGroup
        android:id="@+id/genderRg"
        android:layout_width="219dp"
        android:layout_height="74dp"
        android:layout_marginEnd="8dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="12dp"
        android:gravity="center_horizontal"
        android:orientation="horizontal"
        app:layout_constraintEnd_toStartOf="@+id/guideline"
        app:layout_constraintHorizontal_bias="0.523"
        app:layout_constraintStart_toStartOf="@+id/guideline3"
        app:layout_constraintTop_toBottomOf="@+id/addressEt">

        <RadioButton
            android:id="@+id/maleRd"
            android:layout_width="122dp"
            android:layout_height="wrap_content"
            android:text="Masculino" />

        <RadioButton
            android:id="@+id/femaleRd"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Femenino" />
    </RadioGroup>


    <EditText
        android:id="@+id/addressEt"
        android:layout_width="221dp"
        android:layout_height="40dp"
        android:layout_marginEnd="8dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="12dp"
        android:hint="Dirección"
        app:layout_constraintEnd_toStartOf="@+id/guideline"
        app:layout_constraintHorizontal_bias="0.526"
        app:layout_constraintStart_toStartOf="@+id/guideline3"
        app:layout_constraintTop_toBottomOf="@+id/ageEt" />

    <Button
        android:id="@+id/addClientBtn"
        android:layout_width="222dp"
        android:layout_height="42dp"
        android:layout_marginBottom="8dp"
        android:layout_marginStart="16dp"
        android:layout_marginTop="8dp"
        android:text="Agregar"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="@+id/guideline3"
        app:layout_constraintTop_toBottomOf="@+id/genderRg"
        android:onClick="addClient"
        app:layout_constraintVertical_bias="0.0" />


</android.support.constraint.ConstraintLayout>
```

2.- In ClientsActivity crear un método privado para mostrar un AlertDialog cuando el actionButton es presionado. 
```java
 private void showAlertDialog()
    {
        FloatingActionButton fab = (FloatingActionButton)findViewById(R.id.fab);
        fab.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view)
            {

                AlertDialog.Builder mBuilder = new AlertDialog.Builder(ClientActivity.this);
                cView = getLayoutInflater().inflate(R.layout.dialog_add_client, null);
                mBuilder.setView(cView);
                dialog = mBuilder.create();

                dialog.show();
                dialog.getWindow().setLayout(950, 1200);

            }
        });
    }
```

3.- Agregar el método para agregar clientes en ClientesService.
```java
public interface ClientService {

    @GET("/api/v1/cliente")
    Call  <List<Client>> getClients();

    @POST("/api/v1/cliente")
    Call <Client> addClient(@Body Client client);
}

```
4.- Crear un método publico para agregar un nuevo cliente.
```java
private void addClient(View view)
    {
        dialog.dismiss();

        EditText nameEt = (EditText)cView.findViewById(R.id.nameEt);
        EditText lastNameEt = (EditText)cView.findViewById(R.id.lastNameEt);
        EditText ageEd = (EditText)cView.findViewById(R.id.ageEt);
        EditText addressEt = (EditText)cView.findViewById(R.id.addressEt);
        RadioGroup genderRg = (RadioGroup)cView.findViewById(R.id.genderRg);

        int selectId = genderRg.getCheckedRadioButtonId();

        RadioButton gender = (RadioButton)cView.findViewById(selectId);

        Client client = new Client();
        client.setNombre(nameEt.getText().toString());
        client.setApellidos(lastNameEt.getText().toString());
        client.setEdad(Integer.parseInt(ageEd.getText().toString()));
        client.setDireccion(addressEt.getText().toString());
        ClientResponseForAdd clientResponseForAdd = new ClientResponseForAdd();
        client.setGenero(gender.getText().toString());
        Call<Client> call = clientService.addClient(client);
        call.enqueue(clientResponseForAdd);
    }
```

5.- Crear una clase default para administrar la respuesta del servicio.
```java
 class ClientResponseForAdd implements Callback<Client>
    {

        @Override
        public void onResponse(Call<Client> call, Response<Client> response)
        {
            if(response.code() == 200) {
                Toast.makeText(ClientActivity.this, "Se agrego correctamente.", Toast.LENGTH_SHORT).show();
                Client client = (Client)response.body();
                clients.add(client);
                clientAdapter = new ClientAdapter(ClientActivity.this, clients);
                recyclerView.setAdapter(clientAdapter);
            }

        }



        @Override
        public void onFailure(Call<Client> call, Throwable t)
        {
            Toast.makeText(ClientActivity.this, "Error. Intente más tarde", Toast.LENGTH_SHORT).show();
        }
    }
```