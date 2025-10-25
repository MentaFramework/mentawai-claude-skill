# Mentaway - Basic

**Pages:** 5

---

## Mentawai - Arquitetura

**URL:** http://localhost:8383/mtw/Page/Architecture.html

**Contents:**
  - Arquitetura

O Mentawai é um framework MVC que segue o tradicional paradigma das actions. A figure abaixo resume sua arquitetura:

Uma Action (ação) naturalmente possui um Input e um Output. Ela também tem acesso a três mapas ou contexts (contextos): Application, Session e Cookies. Sempre que uma requisição web é iniciada pelo navegador, uma nova instância da action é criada pelo controlador do Mentawai. O processo de execução de uma action se resume em pegar as informações presentes no input, application, session, cookies, database, arquivos, etc. e gerar outras informações que serão incluídas no output da action. Uma informação importante que é sempre gerada pela execução de qualquer action é uma string com o Result (resultado) que vai determinar a Consequence (consequência) da action. Essa consequência pode ser um forward para um JSP, um redirect para alguma URL, um download de arquivo binário, uma resposta em JSON, etc.

Antes da action ser executada, um ou mais filtros podem ser aplicados a ela. Um filtro intercepta a action de forma que ele possa modificar o input e o output (ou qualquer contexto) antes e após a action ser executada. Os filtros são os principais responsáveis pela alto grau de flexibilidade do framework e pelo baixo acoplamento entre suas funcionalidades. Por examplo, você pode utilizar um filtro para validar as informações contidas no input da action antes mesmo que ela seja executada. Ou checar a sessão para saber se o usuário está autenticado e autorizado para executar aquela action. Ou pegar qualquer exception jogada pela action e dar um forward para um JSP que vai formatar e exibir essa exceção. E muito mais! A maioria das funcionalidades do Mentawai é implementada através de filtros e consequências. O framework já vem com diversos filtros e consequências que você pode utilizar além de permitir de maneira bem simples que você escreva os seus próprios filtros e as suas próprias consequências.

---

## Mentawai - Action Input e Output

**URL:** http://localhost:8383/mtw/Page/InOut.html

**Contents:**
  - Action Input e Output

O contrato básico de um Input de qualquer action:

O Input de uma action oferece diversos métodos para obter valores como Object, int, float, double, boolean, etc. Ele realiza as conversões necessários e tem métodos que retornam um valor default (padrão) caso o parâmetro não esteja presente. Ele também possui métodos para retornar propriedades da requisição HTTP ("remoteAddr, "method", "authType", etc.) através de reflection e qualquer header. Você também pode utilizar o método keys() para listar todos os parâmetros presentes no input da action. A implementação padrão é o RequestInput. Abaixo alguns exemplos:

Obtendo e populando um objeto completo com os parâmetros presentes no input da action:

Vamos assumir que o input da action possui todas as propriedades necessárias para a construção de um objeto User. Você pode pegar uma a uma para construir o seu objeto User ou você pode fazer isso automaticamente com apenas uma chamada:

O contrato básico do Output de qualquer action:

O Output da action é basicamente um Map onde você pode setar qualquer valor para uma string que é a chave. Esse output será posteriormente apresentado para o cliente, seja através de uma página JSP, um template de Velocity ou um renderizador de JSON.

Colocando todas as propriedades de um objeto de uma vez só no output da action:

Vamos assumir que você possui um objeto User que você quer retornar como resultado de uma action. Você pode colocar o objeto inteiro no output e deixar que a camada de visão decida o que fazer com suas propriedades OU você pode extrair e colocar todas as propriedades do objeto de uma vez só no output da action. Isso é útil quando você por exemplo possui um formulário html e você deseja exibir todas as propriedades do objeto nos campos do formulário.

**Examples:**

Example 1 (java):
```java
// pega uma String do input
String username = input.getString("username");
 
// pega o parâmetro "code" e se não encontrar retorna 100
int code = input.getInt("code", 100);
 
// pega um boolean do input
boolean accepted = input.getBoolean("accepted", false);
 
// checkbox: pega um array com todos os valores presentes para o parâmetro "interest"
int[] interestsAsInt = input.getInts("interest");
String[] interestsAsString = input.getStrings("interest");
 
// pega qualquer objeto presente no input da action
MyObject obj = (MyObject) input.getValue("myObject");
 
// pega todos os p
...
```

Example 2 (java):
```java
// Instancie e popule uma instancia do objeto User com apenas uma chamada
User user = input.getObject(User.class);

// Você também pode injetar as propriedades num objeto já instanciado
// o que é bastante útil quando vc quer apenas atualizar algumas propriedades
User user = userDAO.loadById(userId);
input.inject(user);
userDAO.update(user);
```

Example 3 (java):
```java
output.setValue("username", username);
 
output.setValue("user", user);
 
boolean isEmpty = output.isEmpty();
 
// lista todas as chaves com seus respectivos valores
Iterator<String> iter = output.keys();
 
while(iter.hasNext()) {
 
    String key = iter.next();
 
    Object value = output.getValue(key);
 
    System.out.println("Key: " + key + " / Value: " + value.toString());
}
```

Example 4 (java):
```java
User user = userDAO.loadById(userId);
output.setValue("theUser", user);

// OU

output.setObject(user); // pegue todas as propriedades do objeto user e coloque no output da action
```

---

## Mentawai - Action Contexts

**URL:** http://localhost:8383/mtw/Page/Contexts.html

**Contents:**
  - Action Contexts

Um action Context é basicamente um Map com algumas particularidades para facilitar a sua vida.

O Application context: (contexto da aplicação)

O Application context é um Map no escopo da aplicação que você pode utilizar para armazenar informações que devem ser acessíveis pela aplicação como um todo. É um bom lugar para armazenar um cache por exemplo.

A Session context: (contexto da sessão)

A Session context pode ser utilizada para persistir informações ao longo de várias requisições feitas pelo mesmo cliente. Por exemplo, autenticação utiliza a session para saber se o usuário está autenticado ou não. O contexto de sessão suporta o método reset() pra invalidar a session.

The Cookies context: (o contexto de cookies)

Cookies são tratados automaticamente pelo Mentawai e colocados no contexto de Cookies. Você pode facilmente acessar todos os cookies do cliente, remover qualquer cookie e adicionar um novo cookie que será enviado para o navegador do cliente.

Mais controle para os cookies:

Se você quiser adicionar um cookie com parâmetros como max age, domain, etc. tudo que você precisa fazer é setar um Cookie object no contexto ao invés de uma String como fizemos acima.

**Examples:**

Example 1 (java):
```java
Context application = action.getApplication();
 
Collection<User> users = (Collection<User>) application.getAttribute("users");

// ou armazene qualquer coisa
application.setAttribute("myCache", theCache);

// Nota: não faz sentido resetar o application context, logo a linha abaixo vai jogar uma exception
application.reset();
```

Example 2 (java):
```java
Context session = action.getSession();
 
session.setAttribute("user", user);
 
// reseta a sessão
session.reset();
```

Example 3 (java):
```java
Context cookie = action.getCookies();
 
// pegue qualquer cookie enviado pelo navegador
String someCookieValue = (String) cookies.getAttribute("myCookie");

// adicione um novo cookie
cookies.setAttribute("username", username); // será enviado para o browser e persistido lá (cookie = client-side state)
 
// remove um cookie
cookies.removeAttribute("username"); // será removido do navegador do cliente quando a resposta da requisicão for enviada
 
cookies.reset(); // joga UnsupportedOperationException - não faz sentido
```

Example 4 (java):
```java
Cookie cookie = new Cookie("myCookie", "hello cookies!");
cookie.setMaxAge(60 * 60 * 24); // one day...
cookie.setPath("/");

Context cookies = action.getCookies();
cookies.setAttribute("myCookie", cookie);
```

---

## Mentawai - Action Consequences

**URL:** http://localhost:8383/mtw/Page/Consequences.html

**Contents:**
  - Action Consequences

Toda action do Mentawai retorna uma String como resultado que é utilizado pelo application manager para escolher uma consequência (Consequence). Por exemplo, você pode configurar a mesma action para ter duas consequências diferentes dependendo do resultado que ela retorne. Uma consequência pode dar um forward para um JSP de forma que o cliente receba HTML e a outra pode utilizar um JSON renderer para retornar JSON para uma requisição Ajax. A action não toma conhecimento de como a camada de visão vai processar o seu output, ela apenas checa o header da requisição e retorna o resultado apropriado.

DICA: Ao invés de checar o header da requisição em cada action você pode utilizar um filtro global para isso. Consulte a sessão sobre Ajax para ver como isso é feito.

Redirect consequence: // redirect para http://www.myapp.com/MYCONTEXT/congrats.jsp?param1=blah&param2=foo .on(SUCCESS, redir("/congrats.jsp")); // o contexto (MYCONTEXT acima) será incluído, assim como qualquer valor no output da action // redirect para http://www.myapp.com/MYCONTEXT/Book.show.mtw?param1=blah&param2=foo .on(SUCCESS, redir("/Book.show.mtw")); // o contexto (MYCONTEXT acima) será incluído, assim como qualquer valor no output da action // redirect para uma URL setada pela action e também adicione qualquer parametro no output .on(SUCCESS, redir()); // the url não é conhecida e será gerada dinamicamente pela action // a action deve fazer: output.setValue(Redirect.REDIRURL_PARAM, theUrlToRedir); // ou a versão mais curta: redir(theUrlToRedir); // para incluir parametros na url do redirect, vc apenas tem que adicionar parametros ao output da action // se vc não adicionar nada então nenhum parametro é adicionado a URL... output.setValue("param1", "blah"); output.setValue("param2", "foo"); // redirect para http://www.myapp.com/congrats.jsp .on(SUCCESS, redir("//congrats.jsp")); // o context (MYCONTEXT) não será incluído (esse método é raramente necessário)

Você também pode redirecionar para uma action config e o framework irá construir a URL a partir da configuração da ActionConfig:

Para retornar uma imagem ou qualquer arquivo binário:

Para retornar um arquivo a partir do seu input stream você pode fazer:

Ajax é um conceito muito importante e será discutido na sua própria sessão, mas aqui temos um exemplo:

Configurando uma consequência global:

Você também pode configurar uma consequência que ficará disponível para todas as actions. Isso é bastante útil quando temos um filtro global que

*[Content truncated]*

**Examples:**

Example 1 (java):
```java
@Override
public void loadAction() {  
   
    action("/Hello", HelloAction.class, "hi")  
        .on(SUCCESS, fwd("/jsp/hello.jsp"));  
}
```

Example 2 (java):
```java
// redirect para http://www.myapp.com/MYCONTEXT/congrats.jsp?param1=blah&param2=foo
.on(SUCCESS, redir("/congrats.jsp"));  // o contexto (MYCONTEXT acima) será incluído, assim como qualquer valor no output da action

// redirect para http://www.myapp.com/MYCONTEXT/Book.show.mtw?param1=blah&param2=foo
.on(SUCCESS, redir("/Book.show.mtw"));  // o contexto (MYCONTEXT acima) será incluído, assim como qualquer valor no output da action

// redirect para uma URL setada pela action e também adicione qualquer parametro no output
.on(SUCCESS, redir()); // the url não é conhecida e será gerada di
...
```

Example 3 (java):
```java
ActionConfig helloAction = action("/Hello", HelloAction.class, "hi")
    .on(SUCESS, redir("/jsp.hello.jsp"));

action("/User", UserAction.class, "add")
    .on(SUCCESS, redir(helloAction)); // <=== um redir para http://www.mysite.com/MYCONTEXT/User.add.mtw irá ocorrer...
```

Example 4 (java):
```java
// na action:

public class ImageAction extends BaseAction {  
       
    public String send() {  
           
        byte[] image = getImageBytesSomehow();  
           
        output.setValue(StreamConsequence.STREAM, image);  
        output.setValue(StreamConsequence.CONTENT_LENGTH_KEY, image.length);  
       
        // OU a versão mais curta:
        stream(image, image.length);           

        return SUCCESS;  
    }  
}

// no application manager:

.on(SUCCESS, stream("image/jpg"));
```

---

## Mentawai - Filters

**URL:** http://localhost:8383/mtw/Page/Filters.html

**Contents:**
  - Filtros

Filtros são o que permite que o Mentawai implemente a maioria de suas funcionalidades. Você pode configurá-los no application manager por action ou globalmente para todas as action (filtro global). O framework vem de fábrica com vários filtros mas como você verá abaixo é muito fácil criar os seus próprios filtros.

Configurando no application manager:

Um filtro simples de autenticação

DICA: Você não precisa codificar o seu próprio filtro de autenticação porque o Mentawai já vem de fábrica com um filtro completo para isso!

Modificando uma action antes e após a sua execução:

Interceptando a action depois que a consequência foi executada:

**Examples:**

Example 1 (java):
```java
// o filtro será aplicado apenas para a action especificada:

    @Override 
    public void loadActions() {  
           
        action("/Hello", HelloAction.class, "sayHi")
            .filter(new SomeFilter())  
            .on(SUCCESS,   redir("/index.jsp"));  
    }  

// um filtro global será aplicado em todas as actions

    @Override 
    public void loadFilters() {  
           
        filter(new SomeGlobalFilter());  
    }
```

Example 2 (java):
```java
import org.mentawai.core.*;  
   
import java.util.*;  
   
public class CacheFilter implements Filter {  
       
    private static final String KEY = "cache";  
    
    @Override
    public String filter(InvocationChain chain) throws Exception {  
           
        Action action = chain.getAction();  
           
        Context application = action.getApplication();  
           
        Map<String, Object> cache = (Map<String, Object>) application.getAttribute(KEY);  
           
        if (cache != null) {  
               
            Input input = action.getInput
...
```

Example 3 (java):
```java
import org.mentawai.core.*;  
   
public class AuthenticationFilter implements Filter {  
       
    public static final String LOGIN = "login";  

    @Override
    public String filter(InvocationChain chain) throws Exception {  
   
        Action action = chain.getAction();         
           
        Context session = action.getSession();  
           
        if (session.hasAttribute("user")) {  
               
            return chain.invoke();  
               
        }  
           
        return LOGIN;  
    }  

    @Override      
    public void destroy(
...
```

Example 4 (java):
```java
import org.mentawai.core.*;  
   
import java.util.Date;  
   
public class TimerFilter implements Filter {  
       
    @Override
    public String filter(InvocationChain chain) throws Exception {  
           
        Action action = chain.getAction();  
           
        Output output = action.getOutput();  
           
        output.setValue("timeBefore", new Date()); // antes da action ser executada
           
        long now = System.currentTimeMillis();  
           
        String result = chain.invoke(); // action será eventualmente executada aqui (depois de tod
...
```

---
