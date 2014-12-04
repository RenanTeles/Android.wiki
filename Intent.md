Uma Intent (intenção) é uma descrição abstrata de uma operação a ser executada. Ela pode ser utilizada para iniciar  uma Activity, “ativar” um broadcast, enviar uma mensagem para uma aplicação que roda em outro processo etc. Uma Intent faz parte da arquitetura do Android e é um conceito básico que deve ser dominado por todos que desejam programar para Android. 

Sendo assim, em linguagem mais humana, uma Intent representaria uma "Mensagem”, um pedido que é encaminhado ao sistema operacional. O sistema pegará a mensagem, verificará qual é a “Intenção da mensagem” e tomará uma decisão que pode ser desde abrir uma página na Web (um browser abrirá e a página será exibida), fazer uma chamada telefônica ou iniciar uma Actvity. 

Resumindo: podemos criar a Intent e disparar. O sistema tomará as devidas providências. 

### Exemplos

#### Chamar uma tela da aplicação
```java
Intent intent = new Intent(this,ClasseTela2.class); 
intent.putExtra("NomeMensagem", "Minha Mensagem"); 
startActivity(intent);
```

#### Abrir o browser
```java
// Endereço que será aberto
Uri uri = Uri.parse(http://www.programarandroid.com.br);
// Criar a Intent para aquele endereço
Intent intent = new Intent(Intent.ACTION_VIEW, uri);
// Enviar a Intent para o sistema operacional tratar
startActivity(intent);
````