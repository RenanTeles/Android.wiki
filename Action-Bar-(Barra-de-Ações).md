A Action Bar é um widget para atividades que substitui a barra de títulos tradicional do topo da tela (mas apenas para dispositivos com Android 3.0 ou superior). Tudo que está na barra seja na forma de ícone, botão ou texto são conhecidos como _action buttons_. Actions que não cabem na barra ou não são importantes o suficiente são colocados na action overflow (O botão que esconde outros botões). 

#### Removendo o Action Bar
Se você quer remover a Action Bar por qualquer razão, configure o tema para Theme.Holo.NoActionBar. Para isso, vá até values -> styles.xml e edite: 
```java
<style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
``` 
para
``` java
<style name="Theme.NoTitle" parent="@android:style/Theme.Holo.NoActionBar"></style>
```