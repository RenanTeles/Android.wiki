A Action Bar é um widget para atividades que substitui a barra de títulos tradicional do topo da tela (mas apenas para dispositivos com Android 3.0 ou superior). Tudo que está na barra seja na forma de ícone, botão ou texto são conhecidos como _action buttons_. Actions que não cabem na barra ou não são importantes o suficiente são colocados na action overflow (O botão que esconde outros botões). 

#### Adicionar um Action na barra
Todos os Actions Buttons e outros items disponíveis no Action Overflow são definidos no XML Menu Resource ( .: res/menu). Para adicionar um Action na Action Bar, crie um novo arquivo XML no seu projeto, no diretório res/menu/. 
Adicione um elemento <item> pra cada item que você deseja incluir no Action Bar. Por exemplo:

`res/menu/main_activity_actions.xml`
````java
<menu xmlns:android="http://schemas.android.com/apk/res/android" >
    <!-- Search, should appear as action button -->
    <item android:id="@+id/action_search"
          android:icon="@drawable/ic_action_search"
          android:title="@string/action_search"
          android:showAsAction="ifRoom" />
    <!-- Settings, should always be in the overflow -->
    <item android:id="@+id/action_settings"
          android:title="@string/action_settings"
          android:showAsAction="never" />
</menu>
````