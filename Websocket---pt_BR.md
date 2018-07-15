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

* Classe servidor Classe [Chat](https://github.com/cassunde/api-jersey/blob/master/src/main/java/br/com/cassunde/rest/websocket/Chat.java)

Precisamos criar uma classe que vai gerenciar todas as comunicações entre servidor e cliente.

---

* Classe de configuração [EndPointConfigurator](https://github.com/cassunde/api-jersey/blob/master/src/main/java/br/com/cassunde/rest/websocket/ChatServerEndPointConfigurator.java)

Classe recebe a chamada do servidor `tomcat` e inicia o servidor

---

Com essas duas classes acima temos um ambiente básico para troca de informação entre servidor e cliente.

**Servidor enviando mensagem para seus clientes**

Caso seja necessário a envio de informação do servidor para todo os usuário no mesmo canal veja como e simples.