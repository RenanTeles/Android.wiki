Passo a passo para fazer o splash.

#### 1) Coloque a imagem do splash
Coloque na pasta `res/drawable` a imagem em .png desejada.

#### 2) Crie uma classe Splash
Crie uma classe chamada Splash_Screen.

Dentro desta classe cole:
````java
import android.app.Activity;
import android.content.Intent;
import android.os.Bundle;
import android.os.Handler;


public class Splash_Screen extends Activity {

    /** Duração da tela em espera **/
    private final int SPLASH_DISPLAY_LENGTH = 20000;

    /** Chamado quando a Activity é criada por primeiro */
    @Override
    public void onCreate(Bundle icicle) {
        super.onCreate(icicle);
        setContentView(R.layout.splashscreen);

        /* Novo Handler para iniciar a janela principal do App
         * e fecha o Splash depois de alguns segundos*/
        new Handler().postDelayed(new Runnable(){
            @Override
            public void run() {
                /* Cria um Intent que irá iniciar a classe que contém o programa em si. */
                Intent mainIntent = new Intent(Splash_Screen.this,MainActivity.class);
                Splash_Screen.this.startActivity(mainIntent);
                Splash_Screen.this.finish();
            }
        }, SPLASH_DISPLAY_LENGTH);
    }

````

#### 3) Layout
Após criar a classe `Splash_Screen` você deverá criar em `res/layout` um novo .xml. Iremos chamar este .xml de `splashscreen`. Dentro do .xml deverá estar:

````java
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical" android:layout_width="match_parent"
    android:layout_height="match_parent">

    <ImageView
        android:id="@+id/splashscreen"
        android:layout_width="wrap_content"
        android:layout_height="fill_parent"
        android:src="@drawable/Nome_da_imagem"
        android:layout_gravity="center"/>

</LinearLayout>  

````

#### 4) Adicionando no Manifest
Agora, dentro do manifest, cole:

````java
<activity
            android:name=".Splash_Screen"
            android:label="@string/app_name" >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

````
Dentro do Intent é colocado o Splash_Screen como classe principal para iniciar o App.

#### 5) Não esqueça sua classe principal
Ainda dentro do manifest declare logo abaixo do item 4) a Activity que chama a classe principal.

````java
<activity
            android:name=".MainActivity"
            android:label="@string/app_name" >
        </activity>
````

#### 6) Pronto! Splash feito!