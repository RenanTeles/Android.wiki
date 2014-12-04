### Abrindo uma nova janela no Android (Iniciando um segundo Activity) 
Para fazer uma ação de um botão em Android devemos usar on-click event do Android. 
Abra o `fragment_main.xml` (Arquivo Layout) e adicione o `android:onClick` nos atributos do botão:

```javascript
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/button_send"
    android:onClick="sendMessage" />
```

O valor do atributo de `android:onClick`, `"sendMessage"`, é o nome do método em seu _Activity_ que o sistema chama quando o usuário clica em um botão.

Abra a classe MainActivity (Localizado no projeto src/ directory) e adicione o método correspondente:
````java
/** Chamado quando o usuário clica no botão */
public void nomeDaClasseDoBotao(View view) {
    // Faz o que está aqui ao clicar no botão
}
````
Deve-se importar a subclasse View:
````java
import android.view.View;
````
Dentro do método `nomeDoMetodoDoBotao()` crie um [Intent](https://github.com/RenanTeles/Android/wiki/Intent) para chamar um novo Activity. Chamaremos este activity de NovaJanela:

`Intent intent = new Intent(this, NovaJanela.class);`

Deve-se importar a classe Intent:
````java
import android.content.Intent;
````
Para iniciar uma Activity, chame o método `startActivity()` e passe o Intent criado como parâmetro. O sistema recebe a chamada e inicia uma instância de Activity específica para aquele Intent. O código final ficará assim:

````java
public void nomeDaClasseDoBotao(View view) {
        Intent intent = new Intent(this, NovaJanela.class);
        startActivity(intent);
}
````
Agora você precisa apenas criar uma nova Activity com o nome NovaJanela para funcionar.
