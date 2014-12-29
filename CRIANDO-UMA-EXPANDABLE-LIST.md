Olá pessoal, hoje vou mostrar para vocês como é simples de se criar uma Expandable List (Lista expansiva) para Android.

Vamos lá!

#### 1 - Introdução

Uma **Expandable List** é ideal para momentos em que você deseja resumir itens em categorias ou gêneros para ser mais fácil e rápido navegar entre os itens.

#### 2 - Preparando o Ambiente

Vamos começar criando nosso projeto. Eu darei o nome de “ExpandableList” mas se sintam a vontade para escolherem o nome de sua preferência.

![](http://lincolnminto.files.wordpress.com/2013/04/untitled-1.jpg?w=540&h=460)


**Layout Básico**

Após finalizarmos a criação do nosso projeto o Eclipse nos direciona para o Layout principal geralmente nomeado `activity_main.xml`, nesta tela podemos observar uma prévia de como nossa aplicação ficará ao executarmos nosso projeto.

Para criarmos nossa Expandable List precisaremos fazer algumas alterações neste layout.

![](http://lincolnminto.files.wordpress.com/2013/04/untitled-2.jpg?w=540)

Eu estou utilizando a última versão disponível do SDK disponibilizado pela Google através endereço http://developer.android.com/sdk/index.html sendo assim poderá haver alguma alteração nos padrões encontrados por você.

O código original do layout gerado pelo Eclipse (ou a IDE de sua escolha) é este:
````java
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context=".MainActivity" >
 
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/hello_world" />
</RelativeLayout>
````

Para criarmos nossa lista expansiva precisaremos realizar as seguintes mudanças no código:
````java
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
xmlns:tools="http://schemas.android.com/tools"
android:layout_width="match_parent"
android:layout_height="match_parent"
tools:context=".MainActivity" >
 
<ExpandableListView
android:id="@+id/expandableListView1"
android:layout_width="fill_parent"
android:layout_height="fill_parent" >
</ExpandableListView>
</LinearLayout>
````

Fácil né? O que fizemos foi alterar o Layout para um formato linear, excluímos o TextView HelloWorld e acrescentamos nosso componente `ExpandableListView` preenchendo todo o espaço disponível da tela.

#### 3 - Criando Nossas Classes

Vamos abrir nossa classe principal que geralmente recebe o nome de `MainActivity.java`. No meu caso o código original desta classe é o seguinte:
````java
package com.expandablelist;
 
import android.os.Bundle;
import android.app.Activity;
import android.view.Menu;
 
public class MainActivity extends Activity {
 
@Override
protected void onCreate(Bundle savedInstanceState) {
super.onCreate(savedInstanceState);
setContentView(R.layout.activity_main);
}
 
@Override
public boolean onCreateOptionsMenu(Menu menu) {
// Inflate the menu; this adds items to the action bar if it is present.
getMenuInflater().inflate(R.menu.main, menu);
return true;
   }
}
````

Criaremos então nossa referência a ExpandableList que havíamos criado no nosso layout:
````java
ExpandableListView listView = (ExpandableListView) findViewById(R.id.expandableListView1);
````

Logo em seguida adicionamos a lista um `**Adapter**` que conterá as informações que formarão a lista. Para isso utilizamos o código abaixo:
````java
listView.setAdapter(new MeuAdapter());
````
Dessa forma nossa classe `MainActivity.java` ficou assim:
````java
package com.expandablelist;
 
import android.os.Bundle;
import android.app.Activity;
import android.view.Menu;
import android.widget.ExpandableListView;
 
public class MainActivity extends Activity {
 
@Override
protected void onCreate(Bundle savedInstanceState) {
super.onCreate(savedInstanceState);
setContentView(R.layout.activity_main);
ExpandableListView listView = (ExpandableListView) findViewById(R.id.expandableListView1);
listView.setAdapter(new MeuAdapter());
}
 
@Override
public boolean onCreateOptionsMenu(Menu menu) {
// Inflate the menu; this adds items to the action bar if it is present.
getMenuInflater().inflate(R.menu.main, menu);
return true;
   }
}
````
Muito bem! Mas eu sei que como você é esperto deve ter notado que a classe que informamos (`MeuAdapter`) não existe! 

Vamos precisar criá-la!

![](http://lincolnminto.files.wordpress.com/2013/04/untitled-3.jpg)

Essa nossa classe estenderá à `BaseExpandableListAdapter` e deverá implementar todos os seus métodos. Sendo assim nossa classe ficará assim:
````java
package com.expandablelist;
 
import android.view.View;
import android.view.ViewGroup;
import android.widget.BaseExpandableListAdapter;
 
public class MeuAdapter extends BaseExpandableListAdapter{
 
@Override
public Object getChild(int groupPosition, int childPosition) {
// TODO Auto-generated method stub
return null;
}
 
@Override
public long getChildId(int groupPosition, int childPosition) {
// TODO Auto-generated method stub
return 0;
}
 
@Override
public View getChildView(int groupPosition, int childPosition,
boolean isLastChild, View convertView, ViewGroup parent) {
// TODO Auto-generated method stub
return null;
}
 
@Override
public int getChildrenCount(int groupPosition) {
// TODO Auto-generated method stub
return 0;
}
 
@Override
public Object getGroup(int groupPosition) {
// TODO Auto-generated method stub
return null;
}
 
@Override
public int getGroupCount() {
// TODO Auto-generated method stub
return 0;
}
 
@Override
public long getGroupId(int groupPosition) {
// TODO Auto-generated method stub
return 0;
}
 
@Override
public View getGroupView(int groupPosition, boolean isExpanded,
View convertView, ViewGroup parent) {
// TODO Auto-generated method stub
return null;
}
 
@Override
public boolean hasStableIds() {
// TODO Auto-generated method stub
return false;
}
 
@Override
public boolean isChildSelectable(int groupPosition, int childPosition) {
// TODO Auto-generated method stub
return false;
}
}
````

Próximo passo é criar o construtor da nossa classe. Esse nosso construtor receberá como parâmetro um objeto **Context** que usaremos mais a frente.
````java
Context context;
 
public MeuAdapter(Context context) {
this.context = context;
}
````

Agora precisamos do conteúdo de nossa lista expansível. Mas antes, precisamos entender que uma lista expansível não é apenas ‘uma’ lista. Ela é composta de uma segunda lista ou uma sub-lista que contém informações referente as categorias selecionadas.

Sendo assim, criaremos 2 Arrays contendo os valores de ambas as listas conforme exemplificado abaixo:
````java
String[] listaPai = { "Categoria 1", "Categoria 2", "Categoria 3" };
String[][] listafilho = { { "Subcategoria 1", "Subcategoria 1.2" },
{ "Subcategoria 2" }, { "Subcategoria 3" } };
````

Criamos um array simples contendo a lista de categorias e um array bidimensional contendo as sublistas de cada categoria. Mas não é só isso, precisaremos configurar nossas listas para serem corretamente exibidas, fazemos essas alterações nos métodos que implementamos.

Com as alterações realizadas nossa classe `MeuAdapter` ficará assim:
````java
package com.expandablelist;
 
import android.content.Context;
import android.graphics.Typeface;
import android.view.View;
import android.view.ViewGroup;
import android.widget.BaseExpandableListAdapter;
import android.widget.TextView;
 
public class MeuAdapter extends BaseExpandableListAdapter {
 
Context context;
 
// Definindo o conteúdo de nossa lista e sublista
 
String[] listaPai = { "Categoria 1", "Categoria 2", "Categoria 3" };
String[][] listafilho = { { "Subcategoria 1", "Subcategoria 1.2" },
{ "Subcategoria 2" }, { "Subcategoria 3" } };
 
public MeuAdapter(Context context) {
this.context = context;
}
 
@Override
public Object getChild(int groupPosition, int childPosition) {
// TODO Auto-generated method stub
return listafilho[groupPosition][childPosition];
}
 
@Override
public long getChildId(int groupPosition, int childPosition) {
// TODO Auto-generated method stub
return childPosition;
}
 
@Override
public View getChildView(int groupPosition, int childPosition,
boolean isLastChild, View convertView, ViewGroup parent) {
 
// Criamos um TextView que conterá as informações da listafilho que
// criamos
TextView textViewSubLista = new TextView(context);
textViewSubLista.setText(listafilho[groupPosition][childPosition]);
// Definimos um alinhamento
textViewSubLista.setPadding(10, 5, 0, 5);
 
return textViewSubLista;
}
 
@Override
public int getChildrenCount(int groupPosition) {
// TODO Auto-generated method stub
return listafilho[groupPosition].length;
}
 
@Override
public Object getGroup(int groupPosition) {
// TODO Auto-generated method stub
return listaPai[groupPosition];
}
 
@Override
public int getGroupCount() {
// TODO Auto-generated method stub
return listaPai.length;
}
 
@Override
public long getGroupId(int groupPosition) {
// TODO Auto-generated method stub
return groupPosition;
}
 
@Override
public View getGroupView(int groupPosition, boolean isExpanded,
View convertView, ViewGroup parent) {
 
// Criamos um TextView que conterá as informações da listaPai que
// criamos
TextView textViewCategorias = new TextView(context);
textViewCategorias.setText(listaPai[groupPosition]);
// Definimos um alinhamento
textViewCategorias.setPadding(30, 5, 0, 5);
// Definimos o tamanho do texto
textViewCategorias.setTextSize(20);
// Definimos que o texto estará em negrito
textViewCategorias.setTypeface(null, Typeface.BOLD);
 
return textViewCategorias;
}
 
@Override
public boolean hasStableIds() {
// TODO Auto-generated method stub
return false;
}
 
@Override
public boolean isChildSelectable(int groupPosition, int childPosition) {
// Defina o return como sendo true se vc desejar que sua sublista seja selecionável
return false;
}
 
}
````
Basta agora adicionar o parâmetro “**this**” à nossa referência a classe `MeuAdapter()`.
Dessa forma nossa classe principal (`MainActivity`) ficará assim:
````java
package com.expandablelist;
 
import android.app.Activity;
import android.os.Bundle;
import android.view.Menu;
import android.widget.ExpandableListView;
 
public class MainActivity extends Activity {
 
@Override
protected void onCreate(Bundle savedInstanceState) {
super.onCreate(savedInstanceState);
setContentView(R.layout.activity_main);
ExpandableListView listView = (ExpandableListView) findViewById(R.id.expandableListView1);
listView.setAdapter(new MeuAdapter(this));
}
 
@Override
public boolean onCreateOptionsMenu(Menu menu) {
// Inflate the menu; this adds items to the action bar if it is present.
getMenuInflater().inflate(R.menu.main, menu);
return true;
}
 
}
````

Vamos rodar o projeto e ver o resultado:

![](http://lincolnminto.files.wordpress.com/2013/04/2013-04-12-01-28-20.jpeg?w=540)

