#### 1) Crie a classe AboutFragment.java
````java
package com.example.renan.menulateral;

import android.os.Bundle;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.support.v4.app.Fragment;
/**
 * Created by Renan on 16/04/2015.
 */
public class AboutFragment extends Fragment {

    /**
     * Use this factory method to create a new instance of
     * this fragment using the provided parameters.
     *
     * @return A new instance of fragment CitiesFragment.
     */

    public static AboutFragment newInstance() {
        AboutFragment fragment = new AboutFragment();
        return fragment;
    }

    public AboutFragment() {
        // Required empty public constructor
    }

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

    }

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        View v = inflater.inflate(R.layout.fragment_about, container, false);

        return v;
    }


}
````


#### 2) MainActivity.java

````java
package com.example.renan.menulateral;


import android.os.Bundle;
import android.view.LayoutInflater;
import android.view.View;


import it.neokree.materialnavigationdrawer.MaterialNavigationDrawer;



public class MainActivity extends MaterialNavigationDrawer {

    @Override
    public void init(Bundle savedInstanceState) {

        this.addSection(newSection("Renan", new AboutFragment()));
        this.addSection(newSection("Teste", new AboutFragment()));
        this.addSection(newSection("Teste2", new AboutFragment()));
        allowArrowAnimation();

        // create and set the header
        View view = LayoutInflater.from(this).inflate(R.layout.custom_drawer,null);
// ...
        setDrawerHeaderCustom(view);


    }
}

````

#### 3) Build.Gradle

Em build.gradle (module: app) adicione em `dependencies` a linha: `compile 'it.neokree:MaterialNavigationDrawer:1.3.3'` Ficando assim:

````java
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.android.support:appcompat-v7:22.0.0'
    compile 'it.neokree:MaterialNavigationDrawer:1.3.3'

}
````

#### 4) Crie um fragment_about.xml
````xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

</LinearLayout>
````

