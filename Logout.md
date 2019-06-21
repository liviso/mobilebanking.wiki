1.- Crear un nuevo directorio "menu" al nivel de /res.
![](https://snag.gy/yRtlpf.jpg)
2.- Crear un Menu Resource File a nivel /menu

```java
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item
        android:id="@+id/menuLogout"
        android:title="Salir" />
</menu>
```

3.- En ClientActivity hacer override al método onCreateOptionsMenu 
```java
   @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        MenuInflater menuInflater = getMenuInflater();
        menuInflater.inflate(R.menu.menu, menu);
        return true;
    }
```
4.- Nuestra app se visualiza de la siguiente forma:
![](https://snag.gy/wOjWov.jpg)

5.- Ahora necesitamos lanzar acciones para nuestros MenuItems. Hacer override al método onOptionsItemSelected(MenuItem) en ClientActivity:
``` java
 @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        switch(item.getItemId()){
            case R.id.menuLogout:
                Intent intent= new Intent(this, MainActivity.class);
                startActivity(intent);
                finish();
        }
        return super.onOptionsItemSelected(item);
    }
```