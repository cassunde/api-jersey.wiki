# Websocket

Neste projeto estou testando o uso do `websocket` em um ambiente `JAVAEE`, estou usando a implementação [tomcat-websocket](https://github.com/cassunde/api-jersey/blob/master/pom.xml#L156), mas ainda vou fazer um teste usando `wildfly`

* Dependências

```
<dependency>
    <groupId>org.apache.tomcat</groupId>
    <artifactId>tomcat-websocket</artifactId>
    <version>8.0.20</version>
</dependency>
```

---

* Classe servidor [Chat](https://github.com/cassunde/api-jersey/blob/master/src/main/java/br/com/cassunde/rest/websocket/Chat.java)

Essa classe tem a responsabilidade de gerenciar todas as comunicações entre servidor e cliente.

---

* Classe de configuração [EndPointConfigurator](https://github.com/cassunde/api-jersey/blob/master/src/main/java/br/com/cassunde/rest/websocket/ChatServerEndPointConfigurator.java)

Classe recebe a chamada do servidor `tomcat` e inicia o servidor

---

Com essas duas classes acima temos um ambiente básico para troca de informações entre servidor e cliente.

**Servidor enviando mensagem para seus clientes**

Com essa abordagem podemos em cima de alguma ação do sistema enviar uma mensagem do servidor para todos os clientes, assim evitando a necessidade do uso do `setTimeout()` do javascript.

**Canais**

o websocket liga um servidor a vários clientes conectados na mesma `url`. mas caso queiramos ter conversar diferentes com outros clientes?

Na classe servidor esta anotada com 
```
@ServerEndpoint(value="/chat", configurator=ChatServerEndPointConfigurator.class)
``` 

agora vamos criar uma assim

```
@ServerEndpoint(value="/chat/{channel}", configurator=ChatServerEndPointConfigurator.class)
```

agora só implementar uma lógica que preencha essa variável e usar esse canal