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