# Mentaway - Features

**Pages:** 16

---

## Mentawai - Propriedades por Ambiente

**URL:** http://localhost:8383/mtw/Page/Properties.html

**Contents:**
  - Propriedades por Ambiente

Para organizar algumas configurações estáticas (strings como usuário, senha, informações do banco-de-dados, conta smtp, etc.) você pode utilizar um arquivo properties. O Mentawai irá automaticamente carregar o arquivo properties correspondente ao ambiente em que sua aplicação está sendo executada. Os ambientes suportados são: development (DEV ou desenvolvimento), production (PROD ou produção), integration (INT ou integração), quality assurance (QA ou controle de qualidade) e tests (TEST ou testes). Você define o ambiente configurando na máquina que vai rodar a sua aplicação uma variável de ambiente chamada ENV. Se essa variável não estiver presente, o Mentawai assume como padrão o ambiente DEV. Por exemplo, para setar essa variável em Linux você pode executar o seguinte comando:

Localização dos arquivos properties:

Note o arquivo appManager.properties dentro da pasta default. Esse é o arquivo base que é sempre carregado. O que acontece é que você pode redefinir (overwrite) qualquer propriedade desse arquivo com um valor presente no arquivo properties específico do ambiente. Dessa maneira você deve utilizar o arquivo properties default para especificar propriedades que serão comuns a todos os ambiente e redefini-las, quando necessário, no arquivo properties específico do ambiente.

Acessando as propriedades de dento do application manager:

Note que o objeto Props oferece vários métodos úteis para que você tenha acesso as propriedades.

Checando as propriedades na camada de visão:

Você pode utilizar a menta tag propsIf para checar uma propriedade diretamente de dentro de um arquivo JSP. Por examplo, para incluir o google tracking code se uma propriedade for definida como true no arquivo properties, você pode fazer:

**Examples:**

Example 1 (java):
```java
@Override
	public void init(Context application) {
		
		Props props = getProps();
		
		////////////////////////////////////////////
		// TURN ON/OFF DEBUG MODE
		////////////////////////////////////////////
		setDebugMode(props.getBoolean("debug_mode"));
		
		///////////////////////////////////////////////////
		// TURN ON/OFF APP MANAGER AUTO-REDEPLOY FEATURE
        // OBS: Requires http://www.javarebel.com to work
		///////////////////////////////////////////////////
		setReloadable(props.getBoolean("auto_reload"));
		
		//////////////////////////////////////////
		// FOR S
...
```

Example 2 (xml):
```xml
<mtw:propsIf test="include_google_analytics" value="true">
   <!-- o código do google analytics vai aqui -->
</mtw:propsIf>
```

---

## Mentawai - Autenticação

**URL:** http://localhost:8383/mtw/Page/Authentication.html

**Contents:**
  - Autenticação

Com o Mentawai é fácil implementar um mecanismo de autenticação para a sua aplicação web. Todos os detalhes já foram pensados pelo framework e tudo que você tem que fazer é herdar de BaseLoginAction e setar o AuthenticationFilter no seu application manager.

Escrevendo a action de login:

NOTA: Veja que estamos herdando de BaseLoginAction ao invés de BaseAction.

Uma vez que você chama o método setSessionObj, o usuário ficará autenticado até que a session seja invalidada (quando o método reset for chamado ou quando a session expirar).

Setando o filtro de autenticação no application manager:

Protegendo o acesso não-autorizado as actions:

Quando você adiciona o filtro de autenticação como um filtro global, todas as actions precisarão de autenticação para serem acessadas. Entretanto algumas actions por definição não podem ser autenticadas. Por exemplo, uma action de cadastro, a action para login, etc. Para pular a autenticação nesses casos especiais, você pode fazer:

DICA: Embora você possa fazer a mesma coisa para a sua LoginAction, isso não é necessário porque BaseLoginAction implementa a interface AuthenticationFree. Essa é uma maneira alternativa de sinalizar para o controlador que a action não deve ser autenticada.

Protegendo acesso a páginas JSP:

Uma requisição pode ser feita diretamente a uma página JSP, passando por fora do controlador do Mentawai. Para bloquear o acesso sem autenticação a páginas JSP, você pode utilizar a tag do Mentawai abaixo:

Para a sua action de logout, você pode utilizar a LogoutAction que vem com o Mentawai.

E para configurar ela no application manager:

NOTA: De novo não é necessário marcar essa action com bypassAuthentication() porque LogoutAction implementa a interface AuthenticationFree.

Redirecionar para a primeira página acessada depois de um login bem-sucedido:

Para re-enviar o cliente para a página do site que ele tentou acessar sem estar autenticado, tudo que você precisa fazer é indicar no application manager as actions que você deseja que tenham essa funcionalidade:

Se você quiser fazer a mesma coisa para uma página JSP que pode ser acessada diretamente por uma requisição, tudo que você precisa fazer é utilizar a tag requiresAuthentication com o atributo redir="true":

**Examples:**

Example 1 (java):
```java
public class LoginAction extends BaseLoginAction {
	
	public String execute() throws Exception {
		String user = input.getString("username");
		String pass = input.getString("password");
		
		if (user == null || user.trim().equals("")) {
			return ERROR;
		}
		
		if (pass == null || pass.trim().equals("")) {
			return ERROR;
		}
		
		if (!user.equals("saoj") || !pass.equals("abc123")) {
			return ERROR;
		}
		
		setSessionObj(user);
		
		return SUCCESS;
	}
}
```

Example 2 (java):
```java
@Override
    public void loadFilters() {
        
        filter(new AuthenticationFilter());
        on(LOGIN, redir("/jsp/login.jsp"));
    }

    @Override
    public void loadActions() {

        action("/Login", LoginAction.class)    // Nota: quando vc não define nenhum método, o método execute() é chamado
            .on(SUCCESS, redir("/jsp/welcome.jsp"))
            .on(ERROR, fwd("/jsp/login.jsp"));
    }
```

Example 3 (java):
```java
action("/User", UserAction.class, "add")
			.bypassAuthentication()
			.on(ERROR, fwd("/jsp/user/add.jsp"))
			.on(CREATED, fwd("/jsp/index.jsp"));
```

Example 4 (xml):
```xml
<%@ page contentType="text/html; charset=UTF-8"%>
<%@taglib prefix="mtw" uri="http://www.mentaframework.org/tags-mtw/"%>
<mtw:requiresAuthentication />
<html>
<body>
<h2>You must be logged to see this!</h2>
</body>
</html>
```

---

## Mentawai - Autorização

**URL:** http://localhost:8383/mtw/Page/Authorization.html

**Contents:**
  - Autorização

Autorização entra na jogada após o usuário se autenticar com sucesso e geralmente significa Quem acessa o quê?. Mentawai vem de fábrica com uma simples e poderosa abordagem para autorização de usuários. Com o Mentawai, você pode indicar a quais grupos um usuário pertence de forma que o framework de posse dessa informação conceda ou negue acesso a determinadas áreas do sistema. Por exemplo, o sistema pode conter actions que só devem ser acessadas por usuários do grupo ADMIN. Ou ainda algumas partes de uma página que só devem ser exibidas para usuários do grupo EDITOR.

Indicando à quais grupos um usuário pertence:

Você pode passar uma ou mais Strings ("admin", "editor", "guest", etc.) para o método setSessionGroups, que recebe como parâmetro um varargs. Também é possível passar uma lista de enumerations, que são automaticamente convertidos para String.

Autorizando uma action para ser acessada apenas por determinados grupos:

NOTE: A linha 2 acima é equivalente a .authorize("ADMIN", "MASTER")

A autorização é implementada como um filtro que vai retornar o resultado ACCESSDENIED no caso do usuário não estar autorizado a accessar a action. Para esse resultado você pode configurar uma ExceptionConsequence, que como o nome indica joga uma ActionException com a mensagem especificada.

TIP: Ao invés de jogar uma exception, você também pode configurar o resultado ACCESSDENIED para redirecionar para uma página explicando de forma educada para o usuário que ele não pode acessar aquela parte do sistema.

Autorizando páginas JSPs para apenas determinados grupos:

NOTE: A consequência que você configurou para o resultado ACCESSDENIED no application manager será executada pela tag acima caso o usuário não esteja autorizado.

Autorizando partes de uma página JSP para apenas determinados grupos:

DICA: Você também pode utilizar o atributo negate="true" para a tag condicional acima. Todas as tags condicionais do Mentawai suportam esse atributo para inverter a condição.

**Examples:**

Example 1 (java):
```java
public class LoginAction extends BaseLoginAction {
   
   @Override
   public String execute() {
      
      // (...)
               
      setSessionObj(u);
         
      setSessionGroups(u.getGroup());
         
      setSessionLocale(u.getLocale());
         	
      return SUCCESS;
         
   }
}
```

Example 2 (java):
```java
action("/User", UserAction.class, "edit")
			.authorize(Group.ADMIN, Group.MASTER)
			.on(ACCESSDENIED, exception("Only admin and master can modify a user!"))
			.on(ERROR, fwd("/jsp/user/edit.jsp"))
			.on(SHOW, fwd("/jsp/user/edit.jsp"))
			.on(UPDATED, fwd("/jsp/index.jsp"));
```

Example 3 (xml):
```xml
<%@ page contentType="text/html; charset=UTF-8"%>
<%@taglib prefix="mtw" uri="http://www.mentaframework.org/tags-mtw/"%>

<mtw:requiresAuthorization groups="ADMIN, MASTER" />
```

Example 4 (xml):
```xml
<%@ page contentType="text/html; charset=UTF-8"%>
<%@taglib prefix="mtw" uri="http://www.mentaframework.org/tags-mtw/"%>

<mtw:hasAuthorization groups="ADMIN, MASTER">
Apenas usuários autorizados poderão ver essa parte da página.
</mtw:hasAuthorization>
```

---

## Mentawai - Validação

**URL:** http://localhost:8383/mtw/Page/Validation.html

**Contents:**
  - Validação

Com o Mentawai você pode fazer a validação do input dentro da action através da interface Validatable. Você também pode criar um filtro de validação separado para cada action mas a abordagem via interface é a mais recomendada. Abaixo temos um exemplo:

Setando o filtro global de validação no application manager:

Fazendo a validação dentro da action:

Pontos importantes sobre o código acima:

Exibindo mensagens de erro dentro de um JSP:

Você deve usar a tag condicional outError, conforme o exemplo abaixo:

NOTA: A tag outError é uma tag condicional, ou seja, se não há um erro para aquele campo então nada dentro da tag será exibido.

Criando suas próprias regras de validação:

Mentawai já vem de fábrica com diversas regras de validação que você pode utilizar, mas ele também permite facilmente que você crie as suas própias. Para um exemplo prático, dê uma olhada em como a RegexRule foi implementada pelo framework:

Usando valores de substituição em suas mensagens de validação:

O método getTokens() pode ser sobrescrito para retornar um mapa com alguns valores que serão substituídos na mensagem de validação. Por exemplo, a IntegerRule retorna um mapa com os valores min e max de forma que você possa construir a sua mensagem de erro assim:

Adicionando mensagens de erro de validação na mão:

**Examples:**

Example 1 (java):
```java
@Override
	public void loadFilters() {
            filter(new ValidationFilter());
	}
```

Example 2 (java):
```java
public class UserAction extends BaseAction implements Validatable {
	
	private final UserDAO userDAO;
	
	public UserAction(UserDAO userDAO) {
		this.userDAO = userDAO;
	}

	// validação dos campos do formulário HTML
	@Override
	public void prepareValidator(Validator val, String method) {

		// NOTA: Ao invés das chaves do i18n, você também pode escrever a mensagem inteira de erro nos campos abaixo
		// caso vc não queira trabalhar com internacionalização e armazenar todas as suas mensagens num arquivo separado
		// que pode depois ser facilmente traduzido e revisado
		// Ex: Ao 
...
```

Example 3 (java):
```java
val.requiredFields("Campo obrigatório!", "username", "password", "email", "groupId", "languageId");

val.add("username", RegexRule.getInstance(username_regex), "Username inválido!");
```

Example 4 (xml):
```xml
<%@ page contentType="text/html; charset=UTF-8"%>
<%@taglib prefix="mtw" uri="http://www.mentaframework.org/tags-mtw/"%>

<html>
<body>
<h1>Hello Validation!</h1>

<mtw:form action="User.add.mtw" method="post>

Your username: <mtw:input name="username" size="25" />

<mtw:outError field="username">
	<font color="red"><mtw:out /></font>
</mtw:outError>

<br>Your age: <mtw:select name="age" size="1" list="ages">

<mtw:outError field="age">
	<font color="red"><mtw:out /></font>
</mtw:outError>

<br>Your password: <mtw:input type="password" name="password" size="25" />

<mtw:
...
```

---

## Mentawai - Mensagens Dinâmicas

**URL:** http://localhost:8383/mtw/Page/DynamicMessages.html

**Contents:**
  - Mensagens Dinâmicas

Com o Mentawai você pode facilmente exibir mensagens dinâmicas. Geralmente funciona assim: A action executa alguma tarefa; adiciona uma mensagem de sucesso no output da action; o navegador é redirecionado para uma outra action ou JSP; a mensagem de sucesso é exibida para o usuário. Depois disso se o usuário dá um refresh na página a mensagem desaparece. Um exemplo de mensagem dinâmica poderia ser: O seu profile foi atualizado com sucesso!".

NOTA: Alguns frameworks chamam essa técnica de flash scope.

Adicionando uma mensagem de dentro da action: (flash scope)

NOTA: A beleza do flash scope é que ele funciona não apenas com um FORWARD mas também com um REDIRECT. Para poder funcionar com um redirect, o flash scope utiliza a contexto de sessão (session context) de forma transparente.

Exibindo a mensagem no JSP:

NOTA: A tag outMessage é condicional, ou seja, o conteúdo dentro dela só será exibido se houver uma mensagem a ser exibida.

Adicionando erros genéricos (fora do flash scope):

NOTA: Faz mais sentido que as mensagens de ERRO não sejam adicionadas no flash scope. Por isso elas só funcionam com um FORWARD e não com um REDIRECT.

Exibindo na página JSP:

NOTA: A tag outError é condicional, ou seja, o conteúdo dentro dela só será exibido se houver uma mensagem de erro a ser exibida.

**Examples:**

Example 1 (java):
```java
// em qualquer lugar dentro da action (que herda de BaseAction)
addMessage("added_ok"); // mensagem virá de um arquivo i18n (internationalization)

// OR

addMessage("O usuário foi criado com sucesso!");
```

Example 2 (xml):
```xml
<mtw:outMessage>
     <font color="blue"><mtw:out /></font>
</mtw:outMessage>
```

Example 3 (java):
```java
// em qualquer lugar dentro da action (que herda de BaseAction)
addError("bad_username");

// OR

addError("Esse apelido não está disponível!");
```

Example 4 (xml):
```xml
<mtw:outError>
     <font color="red"><mtw:out /></font>
</mtw:outError>
```

---

## Mentawai - Inversão de Controle

**URL:** http://localhost:8383/mtw/Page/IoC.html

**Contents:**
  - Inversão de Controle

O Mentawai possui um completo e poderoso container de Inversão de Controle totalmente integrado com o framework. Dessa maneira você tem a sua disposição as melhores práticas de IoC e DI (Dependency Injection) sem precisar de qualquer outro framework. O Mentawai suporta DI por construtor, por setter, auto-wiring inteligente e muito mais. Veja abaixo como é fácil:

Setando no application manager:

NOTA: As funcionalidades de IoC, DI e Auto-Wiring do Mentawai foram extraídas num framework separado chamado MentaContainer, que permanece totalmente e de forma transparente integrado com o framework.

Injeção de Dependência (DI):

Agora que você escolheu a implementação (JdbcUserDAO) a ser utilizada pela sua aplicação web, a injeção de dependência irá acontecer automaticamente e de forma transparente. Você não precisar se preocupar com nada. Por exemplo:

DI por setter também é suportado:

Dependency wiring (ligação de dependências) também é tratado de forma automática (auto-wiring) e transparente pelo framework. De novo você não precisa se preocupar com nada. Veja um exemplo:

Como você pode ver abaixo, JdbcUserDAO depende de uma BeanSession:

O Mentawai irá automaticamente detectar essa dependência e ligar os objetos, ou seja, ele vai passar a implmenetação de BeanSession que você especificou (MySQLBeanSession) para o construtor do JdbcUserDAO sem que você precise fazer qualquer coisa:

DICA: Inversão de Controle também faz com que seja mais fácil escrever testes automatizados para o seu sistemas, isto é, unit testing e functional testing.

**Examples:**

Example 1 (java):
```java
@Override
	public void loadFilters() {
		
		filter(new MentaContainerFilter());
	}
```

Example 2 (java):
```java
@Override
	public void setupIoC() {
	
		ioc(UserDAO.class, JdbcUserDAO.class); // para a minha interface UserDAO eu quero utilizar a implementação JdbcUserDAO
	}
```

Example 3 (java):
```java
public class UserAction extends BaseAction {
	
	private final UserDAO userDAO;
	
	public UserAction(UserDAO userDAO) {   // <==== Constructor DI: Vai receber um JdbcUserDAO aqui
		this.userDAO = userDAO;
	}

	// (...)
}
```

Example 4 (java):
```java
public class UserAction extends BaseAction {
	
	private UserDAO userDAO;
	
	public UserAction() { 
		
	}

	public void setUserDAO(UserDAO userDAO) {  // <===== Setter DI: Vai receber um JdbcUserDAO aqui
		this.userDAO = userDAO;
	}

	// (...)
}
```

---

## Mentawai - Internacionalização (I18N)

**URL:** http://localhost:8383/mtw/Page/I18N.html

**Contents:**
  - Internacionalização

O Mentawai suporta internacionalização (i18n) de fábrica. Ele faz com que seja muito fácil para a sua aplicação web suportar diversas línguas. Outra funcionalidade muito útil é que todos os arquivos i18n são automaticamente recarregados quando alterados.

Colocando os seus textos dentro de um arquivo i18n:

Um arquivo i18n é apenas um arquivo properties que você coloca dentro da pasta WEB-INF/i18n (ou webapp/i18n em projetos maven). O nome do arquivo deve ser master_locale.i18n. Por exemplo, o arquivo master_en_US.i18n teria o seguinte conteúdo:

NOTA: Como você estará mantendo todos os textos da sua aplicação dentro de um único arquivo, você deve utilizar prefixos para organizar as chaves. Entretanto, como você verá abaixo, você não precisa passar o prefixo junto com a chave quando estiver consultando um texto.

Pegando um texto internacionalizado de dentro da action:

Validação e mensagens dinâmicas suportam i18n automaticamente e você pode passar as chaves do arquivo i18n para o métodos na action.

E você pode obter qualquer texto dentro da action usando o método getLocalizedText

NOTA: Como você pode ver acima o prefixo é inferido do nome da action, logo você não precisa incluí-lo junto com as chaves.

Exibindo textos dentro de uma página JSP:

Internacionalizando imagens e outros arquivos:

Você pode internacionalizar imagens trocando dinamicamente o caminho do arquivo usando a tag i18nDir:

Setando o locale para um usuário autenticado:

Você pode indicar o locale do usuário no momento em que ele se autentica (loga) no seu sistema web. Ele pode ter escolhido um idioma quando ele se cadastrou e essa informação estará salva no banco-de-dados junto com o seu profile. Para setar o locale de um usuário depois que ele se autentica, você deve fazer:

Forçando um determinado locale:

É possível forçar a mudança do locale passando o parâmetro especial lang em qualquer URL da aplicação web:

DICA: É dessa maneira que o Kawai implementa aquelas bandeirinhas no canto superior direito, permitindo uma mudança de idioma em qualquer página do site.

Especificando os locales suportados no application manager:

**Examples:**

Example 1 (java):
```java
#############################################################
# Example of an i18n file: WEB-INF/i18n/master_en_US.i18n    
#############################################################

# General text
title = The Java Community portal!

# For the /jsp/index.jsp page
index.hello = Hello
index.welcome = Welcome to the online Java community!

# For the UserAction
UserAction.required_field = Required Field!
UserAction.bad_username = Invalid username!
UserAction.bad_email = Invalid email!
```

Example 2 (java):
```java
// Validação:
val.requiredFields("required_field", "username", "password", "email", "groupId", "languageId"); // primeiro parâmetro é a chave, depois temos varargs
val.requiredLists("required_field", "groupId", "languageId"); // primeiro parâmetro é a chave, depois temos varargs
val.add("username", RegexRule.getInstance(username_regex), "bad_username"); // validação usando regex

// Adicionando erros de validação na mão
addError("bad_email", "email"); // A chave UserAction.bad_email será localizado assumindo que você está dentro da action UserAction.class

// Mensagens dinâmicas:
addM
...
```

Example 3 (java):
```java
String localizedMsg = getLocalizedText("bad_email"); // UserAction.bad_email => o nome da action é incluída automaticamente como prefixo

String localizedTitle = getLocalizedText("title", true); // true => noPrefix => não use o prefixo, logo a chave pesquisada será apenas "title"
```

Example 4 (xml):
```xml
<%@ page contentType="text/html; charset=UTF-8"%>
<%@taglib prefix="mtw" uri="http://www.mentaframework.org/tags-mtw/"%>

<!-- Primeiro declare que vc vai usar i18n e qual o prefixo que vc deseja utilizar -->
<mtw:useI18N prefix="index" />

<!-- A chave que será procurada dentro do arquivo i18n será index.hello -->
<mtw:i18n key="hello" />

<!-- Se você quiser utilizar uma chave que não possua nenhum prefixo, você pode pular o prefixo com o atribute noPrefix="true" -->
<mtw:i18n key="title" noPrefix="true" />
```

---

## Mentawai - Lista de Dados

**URL:** http://localhost:8383/mtw/Page/DataLists.html

**Contents:**
  - Lista de Dados

Uma aplicação web pode ter uma ou mais listas estáticas que serão exibidas e controladas pela aplicação. Por exemplo, uma lista de estados, uma lista de cargos, uma lista de métodos de pagamento, etc. Com o Mentawai você pode facilmente definir suas listas no banco-de-dados e o framework irá carregá-las automaticamente. Para tal você deve seguir os padrões abaixo:

Lista de dados não internacionalizada:

Lista de dados internacionalizada:

Carregando no application manager:

Exibindo como um combo box dentro de um formulário HTML:

Exibindo o valor de uma lista:

NOTA: O valor exibido estará na língua correta, ou seja, você mais uma vez não precisa se preocupar com nada.

Dentro de uma página JSP:

**Examples:**

Example 1 (xml):
```xml
mysql> select * from genders;
+----+----------+
| id | value    |
+----+----------+
|  1 | Homem    |
|  2 | Mulher   |
+----+----------+
```

Example 2 (xml):
```xml
mysql> select * from genders;
+----+--------+---------------+
| id | locale | value         |
+----+--------+---------------+
|  1 | en_US  | Man           |
|  2 | en_US  | Woman         |
|  1 | pt_BR  | Homem         |
|  2 | pt_BR  | Mulher        |
+----+--------+---------------+
```

Example 3 (java):
```java
@Override
    public void loadLists() {
		addLocalizedLists("groups", "languages"); // internacionalizada

		// OR

		addLists("groups", "languages"); // não-internacionalizada
	}
```

Example 4 (xml):
```xml
<!-- básico -->
<mtw:select name="groupId" list="groups" />

<!-- inclui um item vazio com o valor 0 -->
<mtw:select name="groupId" list="groups" emptyField="true" />
```

---

## Mentawai - Menta Tags

**URL:** http://localhost:8383/mtw/Page/MentaTags.html

**Contents:**
  - Menta Tags

O Mentawai oferece várias tags de JSP totalmente integradas com o framework que você pode utilizar para deixar o seu JSP bem mais limpo e fácil de manter. Abaixo temos alguns exemplos:

DICA: As tags de formulário acima irão re-exibir os seus valores em caso de erro de validação, o que facilita bastante a vida do desenvolvedor.

NOTA: O Mentawai suporta a maioria das tags de formulário juntamente com os seus atributos e você também pode utilizar o atributo extra="someAttr=hello#anotherAttr=23" para incluir qualquer outro atributo não suportado.

Listas e a tag de loop:

DICA: A tag de loop também suporta o atributo counter que você pode utilizar para imprimir o index do elemento, alternar cores, etc.

NOTA: Quando o Mentawai checa um getter para um boolean, ele procura pelos métodos getAdmin(), isAdmin() e hasAdmin() nessa ordem.

Todas as tags condicionais do Mentawai suportam o atributo negate para inverter a condição do IF. Dessa forma você pode facilmente implementar uma tag de else:

NOTA: Todas as tags do Mentawai suportam os atributos mais comuns do HTML, tais como class, id, style, etc. Caso você queira usar algum que ainda não é suportado, basta utilizar o atributo extra="myAttr=aValueHere#anotherAttr=anotherValue"

**Examples:**

Example 1 (xml):
```xml
<mtw:form action="User.add.mtw" method="post">
    Name: <mtw:input type="text" name="fullname" size="50" maxlength="60" /><br/>
    Group: <mtw:select name="groupId" list="groups" emptyField="true" /><br/>
    Username: <mtw:input type="text" name="username" size="20" maxlength="30" /><br/>
    Password: <mtw:input type="password" name="pass" size="20" maxlength="20" /><br/>
    Confirm: <mtw:input type="password" name="conf" size="20" maxlength="20" /><br/>
    Zip: <mtw:input type="text" name="zip" size="20" maxlength="20" /><br/>
    Accept term: <mtw:input type="checkbox" name="acc
...
```

Example 2 (xml):
```xml
<mtw:list value="users">

Minha lista de usuários:

<mtw:isEmpty>
   Você não possui ninguém na sua lista!
</mtw:isEmpty>

<mtw:loop var="u">
    Name: <mtw:out value="u.name"/><br/>
    Email: <mtw:out value="u.email"/><br/>
    Group: <mtw:out value="u.groupId" list="groups" /><br/>
</mtw:loop>

</mtw:list>
```

Example 3 (xml):
```xml
<mtw:if test="user.admim" value="true">
   Você é um admin! <br/>
</mtw:if>

<mtw:if test="user.status" value="2">
    O seu status está pendente. Cheque a sua conta por favor!<br/>
</mtw:if>

<mtw:if test="city" value="Atlanta">
    Como está o tempo em Atlanta? <br/>
</mtw:if>
```

Example 4 (xml):
```xml
<mtw:if test="user.admim" value="true">
    Você é um admin! <br/>
</mtw:if>
<mtw:if test="user.admim" value="true" negate="true">
    Você NÃO é um admin! <br/>
</mtw:if>
```

---

## Mentawai - Custom Tags

**URL:** http://localhost:8383/mtw/Page/CustomTags.html

**Contents:**
  - Custom Tags
    - Tags de Display
    - Tags Condicionais

O Mentawai permite facilmente a criação de suas próprias tags de JSP. Abaixo iremos ver um exemplo de como criar dois tipos de tags: tags de display e tags condicionais.

DICA: Você também pode criar uma tag que utiliza o conteúdo entre a tag. Para isso você pode usar o método getBody().

Repare que como você herdou de PrintTag, você automaticamente tem acesso às seguinte variáveis protected:

NOTA: Se a página JSP for acessada diretamente (passando por fora do controlador) a action será null mas você pode utilizar normalmente as outras variáveis.

Agora para utilizar a sua nova tag você precisa de um arquivo TLD. Isso é uma exigência da API de Servlets, logo salve o arquivo abaixo com o nome taglib.tld e coloque ele dentro da pasta WEB-INF/tld:

Utilize a tag nos seus JSPs:

Repare que como você herdou de ConditionalTag você automaticamente tem acesso às seguinte variáveis protected:

NOTA: Se a página JSP for acessada diretamente (passando por fora do controlador) a action será null mas você pode utilizar normalmente as outras variáveis.

Agora para utilizar a sua nova tag você precisa de um arquivo TLD. Isso é uma exigência da API de Servlets, logo salve o arquivo abaixo com o nome taglib.tld e coloque ele dentro da pasta WEB-INF/tld:

DICA: A class ConditionalTag já inclui o atributo negate que você deve configurar no TLD para que sua tag suporte else.

Utilize a tag nos seus JSPs:

**Examples:**

Example 1 (java):
```java
public class NumberOfFriendsTag extends PrintTag {
    
    public String getStringToPrint() throws JspException {
        
        Output output = action.getOutput();
        
        User user = (User) output.getValue("user");
        
        int nFriends = user.getNumberOfFriends();
        
        if (nFriends == 1) {
            
            return "Você possui um amigo!";
            
        } else if (nFriends == 0) {
            
            return "Você não tem nenhum amigo. Sai da frente do computador!";
            
        } else {
            
            re
...
```

Example 2 (java):
```java
protected ServletContext application;
    protected HttpSession session;
    protected HttpServletRequest req;
    protected HttpServletResponse res;
    protected Action action;
    protected Locale loc;
```

Example 3 (xml):
```xml
<?xml version="1.0" encoding="UTF-8" ?>

<!DOCTYPE taglib
        PUBLIC "-//Sun Microsystems, Inc.//DTD JSP Tag Library 1.2//EN"
        "http://java.sun.com/dtd/web-jsptaglibrary_1_2.dtd">
<taglib>
	<tlib-version>1.0</tlib-version>
	<jsp-version>1.2</jsp-version>
	<short-name>myTags</short-name>
	<display-name>myTags</display-name>

<tag>
 	<name>showNumberOfFriends</name>
 	<tag-class>com.mysite.tag.NumberOfFriendsTag</tag-class>
 	<body-content>empty</body-content>
 	<display-name></display-name>
 </tag>
```

Example 4 (xml):
```xml
<%@ taglib uri="/WEB-INF/tld/taglib.tld" prefix="m" %>
<html><body>
<h1>Hello there!</h1>
<h3><m:showNumberOfFriends /></h3>
</body></html>
```

---

## Mentawai - Conexão com o banco-de-dados

**URL:** http://localhost:8383/mtw/Page/DB.html

**Contents:**
  - Conexão com o Banco-de-Dados

O Mentawai internamente suporta três tipos diferentes de pool de conexões: DBCP, C3P0 and BoneCP. É recomendável utilizar o BoneCP.

Setando no application manager:

O pool de conexões é totalmente integrado com o container de IoC do Mentawai de forma que você pode obter uma connection de qualquer lugar da sua aplicação. Você também não precisa se preocupar em retornar a conexão para o pool porque isso será feito automaticamente pelo container no escope thread local.

A connection será injetada automaticamente em qualquer componente que dependa dela, via construtor ou setter. Por exemplo, para escrever um DAO que depende de uma connection tudo que você precisa fazer é incluir a connection como um parâmetro do construtor do seu DAO:

Ajustando o seu pool de conexões:

A implementação BoneCPConnectionHandler possui um método chamado getBoneCP() que retorna o objeto BoneCP. Com esse objeto você pode configurar o pool de conexões da maneira que você desejar. Todas as implementações de ConnectionHandler oferecem um método para retornar o objeto específico do pool de conexões utilizado.

NOTA: O Mentawai já configura automaticamente os seus pools com as opções mais recomendáveis, logo na maioria dos casos você não terá que se preocupar com qualquer outra configuração.

**Examples:**

Example 1 (java):
```java
@Override
	public ConnectionHandler createConnectionHandler() {

		Props props = getProps();
				
		String driver = props.getString("jdbc.driver");
		String url = props.getString("jdbc.url");
		String user = props.getString("jdbc.user");
		String pass = props.getString("jdbc.pass");
		
		return new BoneCPConnectionHandler(driver, url, user, pass);
	}
```

Example 2 (java):
```java
// dentro da action você pode fazer:

Connection conn = (Connection) input.getValue("conn");
```

Example 3 (java):
```java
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

## Mentawai - ORM e SQL Builder

**URL:** http://localhost:8383/mtw/Page/ORM.html

**Contents:**
  - ORM e SQL Builder

O Mentawai é também um framework de ORM e um poderoso query builder que vai te ajudar a trabalhar com o banco-de-dados. Se você sabe e prefere trabalhar com SQL o Mentawai vai te ajudar bastante a escrever os seus DAOs (Data Access Objects) sem a necessidade de perder tempo com JDBC e facilitando bastante a criação das queries.

NOTA: As funcionalidades de ORM e query builder to Mentawai foram extraídas para um framework independente chamado MentaBean, que permanece totalmente e de forma transparente integrado com o framework.

O bean ou POJO (Plain Old Java Object):

O mapeamente do bean no application manager: (sempre feito programaticamente e nunca com XML ou Annotations)

O DAO (Data Access Object):

Escolhendo o dialeto SQL e a implementação do UserDAO via IoC:

NOTA: Uma BeanSession depende (precisa) de uma database Connection, logo não se esqueça de configurar o banco-de-dados conforme detalhado na seção Conexão com o DB.

Um CRUD simples sem SQL:

Escrevendo JOINs para carregar mais de um bean ao mesmo tempo:

Mapeamento do novo bean no application manager:

O MentaBean oferece muitas outras funcionalidades interessantes que você pode checar na seção de receitas do seu site. Por exemplo, você pode carregar listas de beans, mapear um bean automaticamente via reflection, trabalhar com 3 modos diferentes de update, e muito mais!

**Examples:**

Example 1 (java):
```java
public class User {

		public static enum Status {
			BASIC, PREMIUM, GOLD
		}

		private int id;
		private String username;
		private Date birthdate;
		private Status status = Status.BASIC;
		private boolean deleted;
		private Date insertTime;

		public User() {
		}

		public User(int id) {
			this.id = id;
		}

		// getters e setters vão aqui....
	}
```

Example 2 (java):
```java
// dentro do application manager:

	@Override
	public void loadBeans() {

		bean(User.class, "Users") // o nome da tabela é "Users"
			.pk("id", DBTypes.AUTOINCREMENT)
			.field("username", DBTypes.STRING)
			.field("birthdate", "bd", DBTypes.DATE) // note o nome da coluna diferente no banco-de-dados ("db")
			.field("status", DBTypes.ENUMVALUE.from(User.Status.class))
			.field("deleted", DBTypes.BOOLEANINT)
			.field("insertTime", "insert_time", DBTypes.NOW_ON_INSERT_TIMESTAMP);

	}
```

Example 3 (java):
```java
public class JdbcUserDAO implements UserDAO {

    private final BeanSession beanSession;

    public JdbcUserDAO(BeanSession beanSession) {
        this.beanSession = beanSession;
    }

    // os métodos do DAO para acessar o banco de dados serão implementados aqui...
}
```

Example 4 (java):
```java
// dentro do application manager:

	@Override
	public void setupIoC() {
		
		ioc("beanSession", MySQLBeanSession.class);
		
		ioc("userDAO", JdbcUserDAO.class);
	}
```

---

## Mentawai - Enviando Email

**URL:** http://localhost:8383/mtw/Page/Email.html

**Contents:**
  - Enviando Email

O Mentawai possibilita o envio de mensagens de email de uma maneira extremamente simples. O framework oferece funcionalidades como templates, envio assíncrono e internacionalização de mensagens.

Configurando no application manager:

Exemplo de configuração no arquivo properties para Gmail:

Enviando uma mensagem:

O arquivo com o template:

O arquivo com o template fica dentro da pasta letters/locale no diretório raiz da sua aplicação web. Por exemplo, o arquivo letters/en_US/welcome.txt poderia conter:

NOTA: A primeira linha do template é o título do email que você também pode internacionalizar.

**Examples:**

Example 1 (java):
```java
@Override
	public void init(Context application) {
		
		Props props = getProps();
		
		if (!props.getBoolean("email.send_email")) {
			
			Email.setSendEmail(false); // nenhum email vai ser enviado... bom para testar a aplicacao sem enviar email
			
		} else {
		
			Email.setDefaultHostName(props.getString("email.host")); // o host de SMTP

			Email.setDefaultPort( props.getInt("email.port") ); // a porta SMTP
			
			Email.setDefaultSslConnection( props.getBoolean("email.ssl") ); // precisa de SSL como o gmail?
			
			if (props.getBoolean("email.use_authentication")) { // prec
...
```

Example 2 (xml):
```xml
# Email setup
email.send_email = true
email.host = smtp.gmail.com
email.ssl = true
email.port = 465
email.use_authentication = true
email.user = my.gmail.username@gmail.com
email.pass = abc123
email.from_email = my.gmail.username@gmail.com
email.from_name = The Web Site Name Here
```

Example 3 (java):
```java
// espere até que a mensagem seja enviada: (envio síncrono)
SimpleEmail.sendNow("Sergio Oliveira Jr.", "sergio@sergio.com", "Email test from Mentawai!", "Hi there,\n\nThis is a test!\n\nBye!\n");

// retorne imediatemente e faça o envio numa thread no background (vc vai ter que assumir que o envio não vai falhar e caso falhe não será um problema para a aplicação)
SimpleEmail.sendLater("Sergio Oliveira Jr.", "sergio@sergio.com", "Email test from Mentawai!", "Hi there,\n\nThis is a test!\n\nBye!\n");

// versão html síncrona
HtmlEmail.sendNow("Sergio Oliveira Jr.", "sergio@sergio.com", "E
...
```

Example 4 (java):
```java
User user = getSessionObj();			

			Letter welcome = new TextLetter("welcome.txt"); // <=== esse arquivo também pode ser um template HTML (welcome.html)
			welcome.setAttribute("username", u.getUsername());
			welcome.setAttribute("password", u.getPassword());
			
			try {
			
				String subject = welcome.getSubject(getSessionLocale()); // <=== precisa to locale para escolher a lingua certa
				String body = welcome.getText(getSessionLocale()); // <=== precisa do locale para escolher a lingua certa
			
				SimpleEmail.sendLater(u.getUsername(), u.getEmail(), subject, body); // <=== 
...
```

---

## Mentawai - Upload de Arquivos

**URL:** http://localhost:8383/mtw/Page/FileUpload.html

**Contents:**
  - Upload de Arquivos

O Mentawai facilita bastante o upload de arquivos, abstraindo toda a complexidade do desenvolvedor para variar.

Setando o campo file no formulário HTML:

Indicando que a action vai receber um arquivo no application manager:

O método fileUpload() possui outras opções de parâmetros que você pode utilizar para ajustar o processo de upload:

Pegando o arquivo dentro da action:

NOTA: Se você não apagar o arquivo temporário, eventualmente o framework irá apagá-lo.

Mais métodos que você pode utilizar de FileUpload:

**Examples:**

Example 1 (xml):
```xml
<mtw:form action="HelloFileUpload.mtw" method="post" enctype="multipart/form-data">

Enter an username: <mtw:input name="username" size="25" /><br/>

Enter filename: <input name="theFile" type="file" /><br/>

<input type="submit" value="Enviar">

</mtw:form>
```

Example 2 (java):
```java
action("/File", FileAction.class, "upload")
            .fileUpload()
            .on(SUCCESS, redir(mainAction));
```

Example 3 (java):
```java
fileUpload(int maxInMemorySize); // <=== vai escrever em disco uma vez que o limite em memório foi atingido

fileUpload(int maxInMemorySize, int maxSizeToThrowError); // <=== para evitar que um arquivo gigantesco seja enviado

fileUpload(int maxInMemorySize, String tempDirInsideWebInf); // <=== o diretório onde os arquivos temporários serão salvos

fileUpload(int maxInMemorySize, int maxSizeToThrowError, String tempDirInsideWebInf);
```

Example 4 (java):
```java
public String upload() throws IOException {

		FileUpload fileUpload = (FileUpload) input.getValue("theFile");
		
		File file = getDestinationFile(fileUpload.getOriginalFilename()); // onde vc quer salvar o arquivo que foi enviado?

		FileOutputStream fos = new FileOutputStream(file); // salvando via FileOutputStream

		InputStream is = fileUpload.getInpuStream(); // o input stream do upload (do arquivo enviado)
		byte[] data = new byte[4096];
		int read;
		while((read = is.read(data)) != -1) {
			fos.write(data, 0, read);
		}
		is.close();
		fos.close();
		
		fileUpload.delet
...
```

---

## Mentawai - Ajax

**URL:** http://localhost:8383/mtw/Page/Ajax.html

**Contents:**
  - Ajax

É difícil encontrar atualmente uma aplicação web que não suporte Ajax. O Mentawai facilita bastante o uso de Ajax convertendo o output de qualquer action para JSON ou XML. The Requisição Ajax do navegador: $.getJSON('<mtw:contextPath />/Hello.hi.mtw', function(actionOutput) { alert(actionOutput.msg); }); NOTE: Estamos usando JQuery como o framework Ajax no client-side. Claro que você pode utilizar outro de sua preferência. A action, como qualquer outra: public class HelloAction extends BaseAction { public String hi() { output.setValue("msg", "Hello there!"); return SUCCESS; } } Setando uma consequência Ajax com um JSON renderer: @Override public void loadActions() { action("/Hello", HelloAction.class, "hi") .on(SUCCESS, ajax(new JsonRenderer())); } NOTA: O conversor para JSON do Mentawai pode converter qualquer objeto para JSON logo fique a vontade para colocar o que você quiser no output da action. Isso inclui qualquer collection como List e Map. Retornando listas como JSON: public class HelloAction extends BaseAction { public String hi() { List<String> list = new LinkedList<String>(); list.add("Hello there!"); list.add("Hello again!"); output.setValue("msgs", list); return SUCCESS; } } E no JSP: $.getJSON('<mtw:contextPath />/Hello.hi.mtw', function(actionOutput) { $.each(actionOutput.msgs, function(i,msg) { alert('item ' + i + ': ' + msg); }); }); Fazendo a mesma action suportar requisições Ajax e não-Ajax: public class HelloAction extends BaseAction { public String hi() { output.setValue("msg", "Hello there!"); if (isAjaxRequest()) return AJAX; // o método isAjaxRequest() é herdado de BaseAction return SUCCESS; } } @Override public void loadActions() { action("/Hello", HelloAction.class, "hi") .on(AJAX, ajax(new JsonRenderer())) .on(SUCESS, fwd("/jsp/hello.jsp")); } Usando um filtro global para fazer qualquer action suportar Ajax: @Override public void loadFilters() { // qualque requisição Ajax vai fazer a action retornar o resultado AJAX filter(new AjaxFilter(AJAX)); // e com a consequencia global abaixo, o output da action será convertido e retornado como JSON on(AJAX, ajax(new JsonRenderer())); } } DICA: Uma consequência configurada na action tem precedência sobre uma consequência global. Logo se você tiver uma action que deseja setar uma consequência diferente para o resultado AJAX, fique a vontade para fazer isso na ActionConfig da action.

The Requisição Ajax do navegador:

NOTE: Estamos usando JQuery como o framework Ajax no client-side. Claro q

*[Content truncated]*

**Examples:**

Example 1 (xml):
```xml
$.getJSON('<mtw:contextPath />/Hello.hi.mtw', function(actionOutput) {
            
                alert(actionOutput.msg);
            
            });
```

Example 2 (java):
```java
public class HelloAction extends BaseAction {
	
	public String hi() {
		output.setValue("msg", "Hello there!");
		return SUCCESS;
	}
}
```

Example 3 (java):
```java
@Override
    public void loadActions() {
         
        action("/Hello", HelloAction.class, "hi")
            .on(SUCCESS, ajax(new JsonRenderer()));
         
    }
```

Example 4 (java):
```java
public class HelloAction extends BaseAction {
	
	public String hi() {
		List<String> list = new LinkedList<String>();
		list.add("Hello there!");
		list.add("Hello again!");
		output.setValue("msgs", list);
		return SUCCESS;
	}
}
```

---

## Mentawai - Pretty URLs

**URL:** http://localhost:8383/mtw/Page/PrettyURL.html

**Contents:**
  - Pretty URLs

O controlador do Mentawai suporta search-friendly URLs facilmente. Ao invés de:

http://www.mysite.com/Topic.show.mtw?id=123

http://www.mysite.com/mtw/Topic-show/123/how-to-make-search-friendly-urls-with-mentawai

Mapeando a URL dentro do application manager:

Adicionando nomes aos parâmetros:

Uma pretty URL não possui nomes para os seus parâmetros. O controlador do Mentawai pega os valores da URL e os adiciona no input da action usando índices começando em 1 (um). Logo para a URL:

http://www.mysite.com/mtw/Topic-show/123/how-to-make-search-friendly-urls-with-mentawai

O input da action teria dois valores:

Você pode trabalhar com os índices mas não é muito conveniente. O Mentawai permite que você adicione nomes aos parâmetros no application manager:

Então você pode fazer na action:

Redirecionando para a URL completa:

Na sua action, você pode checar se a URL está correta, isto é, se possui o id com o título correto. Logo se o usuário digitar:

http://www.mysite.com/mtw/Topic-show/123/are-you-crazy

a action irá automaticamente redirecionar para a URL correta. Você pode fazer isso com o seguinte código dentro da action:

NOTE: O método isPrettyURL e getPrettyURL são herdados de BaseAction.

Formatando um texto para ser usado na pretty URL:

O método topic.getPrettyURLFormattedTitle() acima retorna o título no formato correto para ser usado na pretty URL, isto é, sem espaços, acentos, etc. Para formatar qualquer String para ser usada numa pretty URL você pode usar o método abaixo da classe HttpUtils:

**Examples:**

Example 1 (xml):
```xml
<!-- Vc deve mapear todas as URL que começam com /mtw para o mentawai controller -->
	<servlet-mapping>
		<servlet-name>Controller</servlet-name>
		<url-pattern>*.mtw</url-pattern>
		<url-pattern>/mtw/*</url-pattern>
	</servlet-mapping>
```

Example 2 (java):
```java
String id = input.getString("1"); // ===> "123"

String title = input.getString("2"); // ===> "how-to-make-search-friendly-urls-with-mentawai"
```

Example 3 (java):
```java
ActionConfig mainAction = action("/Page", PageAction.class)
        	.prettyURLParams("id", "title")
        	.on(SHOW, redir()) // para a pretty URL
            .on(SUCCESS, fwd("/show_page.jsp"));
```

Example 4 (java):
```java
String id = input.getString("id"); // ===> "123"

String title = input.getString("title"); // ===> "how-to-make-search-friendly-urls-with-mentawai"
```

---
