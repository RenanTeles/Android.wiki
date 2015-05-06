#### 1) 

No `MainActivity.java` adicione a linha  `this.addBottomSection(newSection("Bottom Section",R.drawable.ic_settings_black_24dp,new Intent(this,Settings.class)));`

#### 2) 
Crie a classe `Settings.java` e adicione:

````java
import android.os.Bundle;
import android.support.v7.app.ActionBarActivity;

/**
 * Created by Renan on 06/05/2015.
 */
public class Settings extends ActionBarActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.settings);
    }
}

````

#### 3) 
Em `/layout` crie `settings.xml` e adicione:

````xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical" android:layout_width="match_parent"
    android:layout_height="match_parent">

</LinearLayout>
````