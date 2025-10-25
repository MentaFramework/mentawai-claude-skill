# Mentaway - Extra

**Pages:** 9

---

## Mentawai - Aplicação de Referência

**URL:** http://localhost:8383/mtw/Page/RefApp.html

**Contents:**
  - Aplicação de Referência
    - Usando uma camada de serviços:

O Mentawai possui uma aplicação de referência que implementa várias funcionalidades do framework. Você pode usá-la para estudar o framework ou como um ponto de partida para os seus próprios projetos web. Para testar a aplicação de referência clique aqui. O código-fonte pode ser consultado online aqui e você também pode baixá-lo através do subversion com o comando abaixo:

svn co http://soliveirajr.com/svn/mentatutorials/MentaRefApp/trunk MentaRefApp

Você provavelemente sabe como é fácil criar um projeto para o Eclipse a partir de um projeto do Maven. Vá para dentro do diretório "MentaRefApp" e execute o seguinte comando:

mvn eclipse:eclipse -Dwtpversion=2.0

NOTE: Se você está usando a versão Juno do Eclipse, é preferível importar o projeto diretamente através do import "Existing Maven Projects". O comando acima as vezes cria projetos contendo erros para o Juno.

Você pode fazer o build do projeto com:

E você pode testar a aplicação com o plugin do Jetty:

Para acessar a aplicação você pode ir na URL:

http://localhost:8080/menta

A aplicação web deve aparecer no seu navegador:

Você também pode fazer o deploy do arquivo menta.war gerado pelo build em qualquer web container de sua preferência.

NOTA: A aplicação de referência utiliza o banco-de-dados H2 logo não é necessário fazer nenhum setup para o banco-de-dados. Claro que você pode alterá-la para usar outro banco-de-dados como o MySQL. Para isso bastar criar um database e configurar o seu username e senha no arquivo appManager.properties. O arquivo prod/appManager.properties está configurado para utilizar o MySQL e você pode usá-lo como um exemplo.

A aplicação de referência também está implementada utilizando uma camada extra de serviços. Essa é uma arquitetura alternativa interessante caso você planeje integrar a sua aplicação com web services, ejb, aplicações desktop, etc., ou seja, caso você planeje utilizar a sua aplicação em um ambiente distribuído.

svn co http://soliveirajr.com/svn/mentatutorials/MentaRefAppWithService/trunk MentaRefAppWithService

---

## Mentawai - Debug Mode

**URL:** http://localhost:8383/mtw/Page/DebugMode.html

**Contents:**
  - Debug Mode

Não seria bom se você pudesse ver tudo que acontece dentro do seu framework web? Qual action foi executada, quais filtros foram aplicados, o que está no input e no output da action depois de cada filtro? O Mentawai revela a mágica do seu controlador através do debug mode.

Para ver o debug mode em ação você pode brincar com a aplicação de referência clicando aqui.

Setando o filtro de servlets no web.xml:

O Debug Mode precisa de um filtro de servlet para interceptar a requisição e acrescentar as informações de debug na resposta. No seu arquivo WEB-INF/web.xml você deve acrescentar:

Ligando o modo debug no application manager:

Feito a configuração acima, você pode ligar ou desligar o debug mode diretamente no application manager:

DICA: Você pode colocar as informações de debug dentro de um comentário HTML caso elas estejam interferindo com o layout do seu site.

Usando uma variável do arquivo properties por ambiente:

É provavelmente uma boa idéia ligar o debug mode de acordo com o ambiente que a sua aplicação está sendo executada. Por exemplo, para produção quase que certamente você não vai querer imprimir as informações de debug no seu site. Logo você deve utilizar um arquivo properties por ambiente para especificar essa opção.

**Examples:**

Example 1 (xml):
```xml
<filter>
        <filter-name>DebugFilter</filter-name>
        <filter-class>
            org.mentawai.util.DebugServletFilter
        </filter-class>
    </filter>
    
    <filter-mapping>
        <filter-name>DebugFilter</filter-name>
        <url-pattern>*.jsp</url-pattern>
        <dispatcher>REQUEST</dispatcher> 
        <dispatcher>FORWARD</dispatcher>    
        <dispatcher>INCLUDE</dispatcher>    
        <dispatcher>ERROR</dispatcher>    
    </filter-mapping>
```

Example 2 (java):
```java
@Override
    public void init(Context application) {
        
        setDebugMode(true);
        //or
        setDebugMode(true, true); // a segunda flag te dá a opção de colocar as informações dentro de um comentário html
    }
```

Example 3 (java):
```java
@Override
    public void init(Context application) {
        
        Props props = getProps();
          
        setDebugMode(props.getBoolean("debug_mode"));
        //or
        setDebugMode(props.getBoolean("debug_mode"), props.getBoolean("debug_mode_in_html_comment"));
    }
```

---

## Mentawai - Integração com o Velocity

**URL:** http://localhost:8383/mtw/Page/Velocity.html

**Contents:**
  - Integração com o Velocity

Você pode facilmente usar Velocity com o Mentawai. Para isso basta adicionar um filtro de servlet no seu web.xml. Depois você pode fazer um forward de qualquer action para um template do velocity (arquivos *.vm).

Adicionando o filtro do velocity no web.xml:

Usando qualquer tag do Mentawai dentro de um template do Velocity:

Para chamar qualquer tag de um template do velocity, adicione o seguinte servlet no seu web.xml:

Feito isso você pode misturar velocity e menta tags dentro do mesmo template:

Usando velocity dentro de um arquivo JSP:

Você também pode inverter e usar velocity dentro de um arquivo JSP. Para isso você pode usar a tag mtw:velocity:

**Examples:**

Example 1 (xml):
```xml
<!-- Define the velocity filter -->
<filter>
    <filter-name>VelocityFilter</filter-name>
    <filter-class>
        org.mentawai.velocity.VelocityServletFilter
    </filter-class>
</filter>

<!-- Map the filter to a file extension -->
<filter-mapping>
    <filter-name>VelocityFilter</filter-name>
    <url-pattern>*.vm</url-pattern>
    <dispatcher>REQUEST</dispatcher> 
    <dispatcher>FORWARD</dispatcher>    
    <dispatcher>INCLUDE</dispatcher>    
    <dispatcher>ERROR</dispatcher>    
</filter-mapping>
```

Example 2 (xml):
```xml
<servlet>
    <servlet-name>tags-for-vm</servlet-name>
    <servlet-class>org.apache.jasper.servlet.JspServlet</servlet-class>
    <load-on-startup>3</load-on-startup>  
</servlet>

<servlet-mapping>
    <servlet-name>tags-for-vm</servlet-name>
    <url-pattern>*.vm</url-pattern>    
</servlet-mapping>
```

Example 3 (xml):
```xml
<%@taglib prefix="mtw" uri="http://www.mentaframework.org/tags-mtw/"%>
<!-- example of a hello.vm file -->
<html>
<body>
<!-- mentawai tag -->
<h3>Hello <mtw:out value="username" /> from Mentawai!</h3>
<!-- now velocity -->
<h3>Hello $username with Velocity!</h3>
<!-- do something crazy with velocity -->
#set( $criteria = ["name", "address"] )

#foreach( $criterion in $criteria )
    <h1>$criterion</h1>
#end
</body>
</html>
```

Example 4 (xml):
```xml
<%@taglib prefix="mtw" uri="http://www.mentaframework.org/tags-mtw/"%>
<!-- example of a hello.jsp file -->
<html>
<body>
<!-- mentawai tag -->
<h3>Hello <mtw:out value="username" /> from Mentawai!</h3>
<!-- now velocity -->
<mtw:velocity>
<h3>Hello $username with Velocity!</h3>
<!-- do something crazy with velocity -->
#set( $criteria = ["name", "address"] )

#foreach( $criterion in $criteria )
    <h1>$criterion</h1>
#end
</mtw:velocity>
</body>
</html>
```

---

## Mentawai - Integração com o JRuby

**URL:** http://localhost:8383/mtw/Page/JRuby.html

**Contents:**
  - Integração com o JRuby

Com o Mentawai você pode escrever suas actions (ou a aplicação inteira) com Ruby ou chamar código Ruby a partir de qualquer classe Java. É o melhor de ambos os mundos a sua disposição.

Vá para o site http://www.jruby.org e instale a última versão do JRuby. Depois teste o JRuby na sua linha-de-comando:

[soliveira@sergio-macos ~]$ jruby -v jruby 1.6.7 (ruby-1.8.7-p357) (2012-02-22 3e82bc8) (Java HotSpot(TM) 64-Bit Server VM 1.6.0_29) [darwin-x86_64-java]

Coloque qualquer código ruby dentro de WEB-INF/ruby:

O Mentawai vai carregar e re-carregar esses arquivos caso eles sejam modificados.

Escrevendo uma action em Ruby:

Configurando no application manager:

Chamando qualquer código Ruby de código Java:

Vamos definir uma classe em Ruby:

Agora chame essa classe de dentro da sua action:

Configure a action no app manager:

**Examples:**

Example 1 (python):
```python
# file WEB-INF/ruby/hello_ruby.rb

include_class 'org.mentawai.core.BaseAction'

class HelloRubyAction < BaseAction
  
  def hi
    output["msg"] = "Hello from JRuby !!!!"
    :success
  end
  
end
```

Example 2 (java):
```java
ruby("/HelloRuby", "HelloRubyAction", "hi") // <=== Note que estamos usando o método ruby e não action
			.on(SUCCESS, fwd("/jsp/hello.jsp"));
```

Example 3 (unknown):
```unknown
# file WEB-INF/ruby/users.rb

class Users
  
  def get_users
    a = {}
    a['Sergio'] = 1
    a['Robert'] = 2
    a
  end
  
end
```

Example 4 (java):
```java
public class HelloAction extends BaseAction {
	
	JRubyInterpreter ruby = JRubyInterpreter.getInstance();
	
	@SuppressWarnings("unchecked")
    public String hi() {
		
		Object users = ruby.eval("Users.new");
		
        Map<String, Long> map = (Map<String, Long>) ruby.call(users, "get_users");
        
		Iterator<String> iter = map.keySet().iterator();
		
		StringBuilder sb = new StringBuilder();
		
		while(iter.hasNext()) {
			String name = iter.next();
			long id = map.get(name);
			sb.append(" ").append(name).append(" (id=").append(id).append(")");
		}
		
		output.setVal
...
```

---

## Mentawai - Stateful Actions

**URL:** http://localhost:8383/mtw/Page/Sticky.html

**Contents:**
  - Stateful Actions

Mentawai offers stateful actions to persist state across multiple requests from the same client without requiring you to use the old and akward http session object. Let's see an example.

Take the classical Number Guess game, where you try to guess a number between 0 and 100 while the computer tells you if your guess is higher or lower than the correct answer. There can be a lot of state that needs to be maintained like: The secret number (the correct answer) How many guesses have I done so far How long have I been trying to guess

The standard solution to this problem is to place everything inside the user session (HttpSession), but Mentawai offers you a more natural solution: Stateful or Sticky Actions.

Sticky Actions will persist its state across multiple invocations from the time you call adhere() until you release the action by calling disjoin(), in other words, the same action instance will be used for consecutive action requests. You can also trap the onRemoved() callback for when the session expires or gets invalidated before the disjoin() method is called. (For example when the user leaves the page or closes the browser).

Below is an example of how you could implement the Number Guess game using the session. Then we show an alternative implementation using sticky actions:

Implementing the Number Guess game using the session:

Implementing the Number Guess games using a stateful action:

**Examples:**

Example 1 (java):
```java
public class NumberGuess extends BaseAction {
      
      public static final String BINGO = "bingo";
      public static final String FIRST = "first";
      public static final String WRONG = "wrong";    
      
      private static final Random random = new Random();
      
      private void incrementGuesses() {
          
          Integer i = (Integer) session.getAttribute("guesses");
          
          session.setAttribute("guesses", new Integer(i.intValue() + 1));
          
      }
      
      public String execute() {
          
          // Check if a game is in
...
```

Example 2 (java):
```java
public class NumberGuessSticky extends BaseAction {
      
      public static final String BINGO = "bingo";
      public static final String FIRST = "first";
      public static final String WRONG = "wrong";    
      
      // because this action is sticky, you can keep your values here across requests...
      private int answer = -1;
      private int guesses = 0;
      
      private static final Random random = new Random();
      
      public String execute() {
          
          System.out.println("Executing action: " + this.toString());
          
          // Check
...
```

---

## Mentawai - Pojo Actions

**URL:** http://localhost:8383/mtw/Page/PojoActions.html

**Contents:**
  - Pojo Actions

Com o Mentawai você pode utilizar qualquer Pojo (Plain Old Java Object) como sua action. Dessa maneira você pode escrever sua action com 0% (isso mesmo, 0%, nem mesmo annotations) de acoplamento com o framework.

Escrevendo sua action como um Pojo:

NOTA: Todas as propriedades da sua Pojo Action serão colocadas automaticamente no output da action. Logo para a pojo action acima o método getMsg() será chamado e colocado no output da action com a chave "msg".

Nada muda para configurar a action no application manager:

Como o controlador escolhe o método da action:

O controlador do Mentawai ordena os parâmetros da requisição por ordem alfabética e tenta encontrar um método que pode receber esses parâmetros. Por exemplo:

http://www.myapp.com/HelloPojo.addTwoNumbers.mtw?b=2&a=3

Se você quizer escolher a ordem dos parâmetros, você pode usar o método methodParams() no application manager. Por exemplo:

DICA: Você também pode usar o methodParam() quando há muitos parâmetros na requisição e você quer escolher quais serão utilizados pela action.

**Examples:**

Example 1 (java):
```java
public class HelloPojo {
     
    private String msg;
     
    public void sayHello() {
        msg = "hello from sayHello method!";
        // assume result is SUCCESS when method returns void        
    }
     
    public String sayHi() {
        msg = "hi from sayHiMethod!";
        return "success";
        // you can return anything here and the toString() method will be used to create a result
        // if you return null, then the result will be assumed to be "null"
    }
     
    public void addTwoNumbers(int number1, int number2) {
        msg = "Result1: " + (nu
...
```

Example 2 (java):
```java
action("/HelloPojo", HelloPojo.class) // Note: Since we did not specify any method, all methods will use this configuration
			.on(SUCCESS, fwd("/jsp/hello.jsp"));
```

Example 3 (java):
```java
addTwoNumbers(3, 2); // a=3, b=2 even though in the query string the parameter 'b' comes before 'a'
```

Example 4 (java):
```java
action("/HelloPojo", HelloPojo.class) // Note: Since we did not specify any method, all methods will use this configuration
			.methodParams("b", "a")
			.on(SUCCESS, fwd("/jsp/hello.jsp"));
```

---

## Mentawai - Tag de Paginação

**URL:** http://localhost:8383/mtw/Page/PaginatorTag.html

**Contents:**
  - Tag de Paginação

O Mentawai vem com uma tag bem legal que vai paginar qualquer lista de objetos sem exigir qualquer esforço do desenvolvedor. Tudo que você tem que fazer é colocar a sua lista de objetos no output da action e o paginator tag vai exibir corretamente os elementos de cada página, os índices, etc. Para ver um exemplo clique aqui. Abaixo mostramos como utilizar a tag nos seus JSPs:

**Examples:**

Example 1 (xml):
```xml
<!-- "myList" is a list in the action output -->
<mtw:paginator size="5" value="myList">
 
    <mtw:isEmpty negate="true">
 	
 		<h5>Results <mtw:resultFrom /> - <mtw:resultTo /> of <mtw:resultTotal /></h5>
 		
    </mtw:isEmpty>
 
    <mtw:hasPrevious>
         
        <a href="/HelloPaginator.mtw?page=<mtw:out />"><b>Prev</b></a>  
         
    </mtw:hasPrevious>
     
    <mtw:pageNumbers pagesToShow="3">
     
        <mtw:isCurrPage>
            <mtw:out />  
        </mtw:isCurrPage>
        
        <mtw:isCurrPage negate="true">
            <a href="/HelloPagina
...
```

---

## Mentawai - Hibernate Integration

**URL:** http://localhost:8383/mtw/Page/Hibernate.html

**Contents:**
  - Hibernate Integration

Mentawai supports Hibernate the same way it supports a connection to the database, but instead of configuring a connection handler you setup a Hibernate session handler in the application manager.

Setting up the session handler in the application manager:

The session handler works as a session pool and it is fully integrated with the IoC container so you can get a session from anywhere. You also need not worry about closing the session because this is done automatically by the container in the thread local scope.

The session will be injected automatically in any component that depends on it, by setter or constructor. For example, to write a DAO that depends on the hibernate session all you have to do is include a session parameter in the constructor:

Getting a connection to the database:

The session handler also has a connection handler inside of it, so when you set a session handler you are also setting a connection handler. Therefore you have the same features you have with a DB Connection and you can get and inject a connection from and to anywhere.

NOTE: The connection provided by the session handler will be unrelated to any other session provided by the session handler. If you want to get the connection from a specific session, read below.

Getting around the deprecated session.connection() method:

Hibernate has decided to deprecate the session.connection() method. To work around that you can use the method below from the HibernateUtils class provided by Mentawai:

**Examples:**

Example 1 (java):
```java
@Override
	public SessionHandler createSessionHandler() {
		
		Props props = getProps();
		
		hibernateConfig = new Configuration();
					
		hibernateConfig.addAnnotatedClass(User.class); // register your annotated beans here...
		
		hibernateConfig.setProperty("hibernate.dialect", props.getString("hibernate.dialect"));
		hibernateConfig.setProperty("hibernate.connection.driver_class", props.getString("jdbc.driver"));
		hibernateConfig.setProperty("hibernate.connection.url", props.getString("jdbc.url"));
		hibernateConfig.setProperty("hibernate.connection.username", props.getString
...
```

Example 2 (java):
```java
// inside the action you can just do:

Session session = (Session) input.getValue("session");
```

Example 3 (java):
```java
public class HibernateUserDAO implements UserDAO {
 
    private final String blah;
    private final Session session;
    private final int foo;
 
    public HibernateUserDAO(String blah, Session session, int foo) {
        this.blah = blah;
        this.session = session;
        this.foo = foo;
    }
}
```

Example 4 (java):
```java
// in the action:
Connection conn = (Connection) input.getValue("conn");

// through IoC:
public class JdbcUserDAO implements UserDAO {
 
    private final String blah;
    private final Connection conn;
    private final int foo;
 
    public JdbcUserDAO(String blah, Connection conn, int foo) {
        this.blah = blah;
        this.conn = conn;
        this.foo = foo;
    }
}
```

---

## Mentawai - Using Jetty + JRebel + Maven

**URL:** http://localhost:8383/mtw/Page/JRebel.html

**Contents:**
  - Jetty + JRebel + Maven

Para atingir uma alta produtividade é fundamental usar o JRebel da ZeroTurnaround para que suas alterações sejam recarregadas automaticamente sem que seja necessário o reload do contexto ou o restart do container. Abaixo mostraremos como você pode colocar qualquer aplicação feita com o Mentawai para rodar com o Jetty + Maven + JRebel.

Configurando Jetty no Maven:

Adicione o plugin abaixo no pom.xml do seu projeto:

Iniciando Jetty com JRebel:

Utilize o script abaixo para iniciar o Jetty passando os parâmetros necessários para utiliza o JRebel:

#!/bin/bash export REBEL_HOME=~/JRebel export MAVEN_OPTS="-noverify -javaagent:$REBEL_HOME/jrebel.jar $MAVEN_OPTS" mvn jetty:run

**Examples:**

Example 1 (xml):
```xml
<plugin>
    		<groupId>org.mortbay.jetty</groupId>
    		<artifactId>jetty-maven-plugin</artifactId>
    		<version>7.1.0.v20100505</version>
    		<configuration> 
    		    <webApp>${basedir}/target/${project.artifactId}.war</webApp>
				<webAppConfig>
					<contextPath>/${project.artifactId}</contextPath>
    			</webAppConfig>
    			<reload>manual</reload>
				<connectors>
					<connector implementation="org.eclipse.jetty.server.bio.SocketConnector">
						<port>8080</port>
					</connector>
				</connectors> 
    		</configuration>
    	</plugin>
```

---
