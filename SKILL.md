---
name: mentawai
description: Documentação e guias do framework Mentawai
---

# Mentawai Skill

Assistência completa para desenvolvimento com Mentawai - um framework Java MVC seguindo o paradigma tradicional de actions com filtros poderosos, consequências e arquitetura flexível.

## Quando Usar Esta Skill

Esta skill deve ser acionada quando:
- Construir ou configurar aplicações MVC com Mentawai
- Trabalhar com Actions, Filters ou Consequences no Mentawai
- Implementar autenticação, autorização ou validação
- Configurar manipulação de Input/Output ou gerenciamento de Context
- Depurar código ou problemas de configuração do Mentawai
- Implementar respostas Ajax com JSON
- Trabalhar com tags JSP (mtw:out, mtw:form, etc.)
- Integrar templates Velocity ou JRuby com Mentawai
- Configurar application manager ou propriedades específicas por ambiente
- Perguntas sobre arquitetura, filtros ou melhores práticas do Mentawai

## Conceitos Fundamentais

### Arquitetura
Mentawai é um **framework MVC** com paradigma baseado em actions:
- **Action**: Possui Input e Output, acessa contextos de Application/Session/Cookie
- **Filters**: Interceptam actions antes/depois da execução para adicionar funcionalidades (validação, auth, etc.)
- **Consequences**: Determinam o que acontece após execução da action (forward, redirect, JSON, etc.)
- **Contexts**: Application (aplicação toda), Session (por cliente), Cookies (estado client-side)

### Fluxo Principal
1. Requisição chega → Controlador cria instância da Action
2. Filtros executam (antes da action)
3. Action processa Input → gera Output + string de Resultado
4. Filtros executam (depois da action)
5. Consequência executa baseada no Resultado (forward JSP, redirect URL, retorna JSON, etc.)

## Referência Rápida

### Exemplo 1: Action Básica com Forward
**Descrição**: Action simples que processa input e faz forward para JSP

```java
// Classe Action
public class HelloAction extends BaseAction {
    public String hi() {
        String username = input.getString("username");
        output.setValue("msg", "Olá " + username + "!");
        return SUCCESS;
    }
}

// Configuração no Application Manager
@Override
public void loadActions() {
    action("/Hello", HelloAction.class, "hi")
        .on(SUCCESS, fwd("/jsp/hello.jsp"));
}
```

### Exemplo 2: Gerenciamento de Sessão
**Descrição**: Armazenar e resetar dados da sessão

```java
Context session = action.getSession();

// Armazena usuário na sessão
session.setAttribute("user", user);

// Reseta/invalida a sessão
session.reset();
```

### Exemplo 3: Gerenciamento de Cookies
**Descrição**: Ler, adicionar e remover cookies com controle total

```java
Context cookies = action.getCookies();

// Obter valor do cookie
String username = (String) cookies.getAttribute("myCookie");

// Adicionar novo cookie
cookies.setAttribute("username", username);

// Remover cookie
cookies.removeAttribute("username");

// Adicionar cookie com opções (max age, domain, etc.)
Cookie cookie = new Cookie("myCookie", "olá!");
cookie.setMaxAge(60 * 60 * 24); // um dia
cookie.setPath("/");
cookies.setAttribute("myCookie", cookie);
```

### Exemplo 4: População Automática de Objeto a partir do Input
**Descrição**: Popula automaticamente objeto a partir dos parâmetros da requisição

```java
// Uma linha para criar e popular objeto User
User user = input.getObject(User.class);

// Ou injetar em objeto existente (útil para atualizações)
User user = userDAO.loadById(userId);
input.inject(user);
userDAO.update(user);
```

### Exemplo 5: Filtro de Autenticação
**Descrição**: Proteger actions com requisito de autenticação

```java
// Action de login
public class LoginAction extends BaseLoginAction {
    public String execute() throws Exception {
        String user = input.getString("username");
        String pass = input.getString("password");

        if (authenticate(user, pass)) {
            setSessionObj(user); // Marca usuário como autenticado
            return SUCCESS;
        }
        return ERROR;
    }
}

// Application Manager
@Override
public void loadFilters() {
    filter(new AuthenticationFilter());
    on(LOGIN, redir("/jsp/login.jsp"));
}

@Override
public void loadActions() {
    action("/Login", LoginAction.class)
        .on(SUCCESS, redir("/jsp/welcome.jsp"))
        .on(ERROR, fwd("/jsp/login.jsp"));

    // Pular autenticação para actions específicas
    action("/User", UserAction.class, "add")
        .bypassAuthentication()
        .on(CREATED, fwd("/jsp/index.jsp"));
}
```

### Exemplo 6: Validação na Action
**Descrição**: Validar campos do input com validadores built-in

```java
public class UserAction extends BaseAction implements Validatable {

    @Override
    public void prepareValidator(Validator val, String method) {
        // Campos obrigatórios
        val.requiredFields("Campo obrigatório!",
            "username", "password", "email");

        // Validação com regex
        val.add("username",
            RegexRule.getInstance(username_regex),
            "Username inválido!");

        // Validação de email
        val.add("email", EmailRule.getInstance(),
            "Email inválido!");
    }

    public String add() {
        User user = input.getObject(User.class);
        userDAO.insert(user);
        addMessage("Usuário criado com sucesso!");
        return SUCCESS;
    }
}

// Application Manager
@Override
public void loadFilters() {
    filter(new ValidationFilter());
}
```

### Exemplo 7: Autorização por Grupos
**Descrição**: Restringir actions a grupos específicos de usuários

```java
// Na action de login - atribuir grupos
setSessionGroups("ADMIN", "EDITOR");

// Application Manager - proteger action
action("/User", UserAction.class, "edit")
    .authorize(Group.ADMIN, Group.MASTER)
    .on(ACCESSDENIED, exception("Apenas admin pode modificar usuários!"))
    .on(UPDATED, fwd("/jsp/index.jsp"));
```

### Exemplo 8: Redirect com Parâmetros
**Descrição**: Redirecionar com parâmetros na query string

```java
// Redirect inclui contexto e valores do output
.on(SUCCESS, redir("/congrats.jsp"));
// Resultado: http://www.myapp.com/MYCONTEXT/congrats.jsp?param1=value1

// Adicionar parâmetros ao redirect
output.setValue("param1", "blah");
output.setValue("param2", "foo");
.on(SUCCESS, redir("/Book.show.mtw"));
// Resultado: http://www.myapp.com/MYCONTEXT/Book.show.mtw?param1=blah&param2=foo

// URL dinâmica de redirect definida pela action
output.setValue(Redirect.REDIRURL_PARAM, theUrlToRedir);
.on(SUCCESS, redir());
```

### Exemplo 9: Filtro Customizado
**Descrição**: Criar filtro para executar antes/depois da action

```java
public class AuthenticationFilter implements Filter {

    public static final String LOGIN = "login";

    @Override
    public String filter(InvocationChain chain) throws Exception {
        Action action = chain.getAction();
        Context session = action.getSession();

        if (session.hasAttribute("user")) {
            // Usuário autenticado, continuar
            return chain.invoke();
        }

        // Não autenticado, retornar resultado LOGIN
        return LOGIN;
    }
}
```

### Exemplo 10: Propriedades Específicas por Ambiente
**Descrição**: Carregar configuração por ambiente (DEV/PROD/etc.)

```java
@Override
public void init(Context application) {
    Props props = getProps(); // Carrega baseado na variável ENV

    setDebugMode(props.getBoolean("debug_mode"));
    setReloadable(props.getBoolean("auto_reload"));

    String dbUrl = props.get("db.url");
    String dbUser = props.get("db.username");
}
```

**JSP - Condicional por propriedade**:
```xml
<mtw:propsIf test="include_google_analytics" value="true">
   <!-- Código do Google Analytics vai aqui -->
</mtw:propsIf>
```

## Arquivos de Referência

Esta skill inclui documentação completa em `references/`:

### basic.md
Conceitos fundamentais do framework:
- **Arquitetura**: Action, Input, Output, Filters, Consequences
- **Input/Output**: Obter parâmetros de requisição, popular objetos, setar valores de output
- **Contexts**: Gerenciamento de Application, Session, Cookie
- **Consequences**: Forward, Redirect, Stream (arquivos binários), renderização JSON
- **Filters**: Criar filtros, filtros globais vs específicos por action

**Use quando**: Aprender o básico do framework, entender fluxo MVC, trabalhar com contextos

### features.md
Funcionalidades avançadas e casos de uso comuns:
- **Propriedades por Ambiente**: Gerenciamento de configuração DEV/PROD
- **Autenticação**: Actions de login, AuthenticationFilter, gerenciamento de sessão
- **Autorização**: Controle de acesso baseado em grupos para actions e páginas JSP
- **Validação**: Validação de input com regras built-in, validadores customizados
- **Mensagens Dinâmicas**: Mensagens flash scope, notificações de sucesso/erro
- **Inversão de Controle**: Configuração de injeção de dependências

**Use quando**: Implementar auth/authz, validação, configurações por ambiente, flash messages

### extra.md
Integração e tópicos avançados:
- **Aplicação de Referência**: Aplicação exemplo com melhores práticas
- **Modo Debug**: Habilitar logging detalhado de requisição/resposta
- **Integração com Velocity**: Usar templates Velocity ao invés de JSP
- **Integração com JRuby**: Escrever actions em Ruby, chamar Ruby de Java
- **Stateful Actions**: Manter estado da action através de múltiplas requisições (sticky actions)
- **POJO Actions**: Actions com zero acoplamento sem dependências do framework
- **Tag de Paginação**: Paginar listas facilmente

**Use quando**: Integrar outras tecnologias, depurar, explorar aplicação de referência

### other.md
Documentação adicional e tópicos diversos

**Use quando**: Precisar de informações não cobertas em outras categorias

## Trabalhando com Esta Skill

### Para Iniciantes
1. Comece com **basic.md** - entenda Action, Input/Output, Contexts
2. Revise os exemplos 1-4 da Referência Rápida para padrões fundamentais
3. Veja a Aplicação de Referência (extra.md) para exemplos completos
4. Pratique com actions simples e forwards antes de usar filtros

### Para Implementar Funcionalidades
- **Autenticação**: Veja features.md → seção Authentication + Exemplo 5
- **Validação**: Veja features.md → seção Validation + Exemplo 6
- **Autorização**: Veja features.md → seção Authorization + Exemplo 7
- **Filtros**: Veja basic.md → seção Filters + Exemplo 9
- **Configuração**: Veja features.md → seção Properties + Exemplo 10

### Para Padrões Específicos de Código
- **População de objeto a partir de requisição**: Exemplo 4, basic.md seção Input
- **Gerenciamento de Session/Cookie**: Exemplos 2-3, basic.md seção Contexts
- **Redirects com parâmetros**: Exemplo 8, basic.md seção Consequences
- **Filtros customizados**: Exemplo 9, basic.md seção Filters
- **POJO actions (zero acoplamento)**: extra.md → seção POJO Actions

### Debugging e Resolução de Problemas
1. Habilite o Debug Mode (extra.md) para ver filtros, input/output por requisição
2. Verifique configuração do Application Manager (mapeamento de actions, filtros, consequências)
3. Verifique setup de autenticação/autorização se acesso negado
4. Verifique regras de validação se input rejeitado
5. Revise ordem dos filtros - filtros globais se aplicam a todas as actions

## Padrões Comuns

### Padrão: Action CRUD Completa com Validação
```java
public class UserAction extends BaseAction implements Validatable {

    private final UserDAO userDAO;

    public UserAction(UserDAO userDAO) {
        this.userDAO = userDAO;
    }

    @Override
    public void prepareValidator(Validator val, String method) {
        if ("add".equals(method) || "edit".equals(method)) {
            val.requiredFields("Obrigatório!", "username", "email");
            val.add("email", EmailRule.getInstance(), "Email inválido!");
        }
    }

    public String add() {
        User user = input.getObject(User.class);
        userDAO.insert(user);
        addMessage("Usuário criado!");
        return SUCCESS;
    }

    public String edit() {
        int id = input.getInt("id");
        User user = userDAO.loadById(id);
        input.inject(user);
        userDAO.update(user);
        addMessage("Usuário atualizado!");
        return SUCCESS;
    }
}
```

### Padrão: Resposta Ajax JSON
```java
// Verificar se é requisição Ajax e retornar consequência apropriada
// Dica: Use filtro global ao invés de verificar em cada action

// Application Manager
action("/User", UserAction.class, "add")
    .on(SUCCESS, json())  // Retorna JSON para Ajax
    .on(ERROR, json());   // Também pode retornar erros como JSON
```

### Padrão: Download de Arquivo/Stream Binário
```java
public class ImageAction extends BaseAction {

    public String send() {
        byte[] image = getImageBytes();
        stream(image, image.length);
        return SUCCESS;
    }
}

// Application Manager
action("/Image", ImageAction.class, "send")
    .on(SUCCESS, stream("image/jpg"));
```

## Referência de Tags JSP

Tags comuns do Mentawai para views:

```xml
<%@taglib prefix="mtw" uri="http://www.mentaframework.org/tags-mtw/"%>

<!-- Exibir valor -->
<mtw:out value="username" />

<!-- Formulário com auto-população -->
<mtw:form action="User.add.mtw" method="post">
    <mtw:input name="username" size="25" />
    <mtw:input type="password" name="password" size="25" />
</mtw:form>

<!-- Erros de validação -->
<mtw:outError field="username">
    <font color="red"><mtw:out /></font>
</mtw:outError>

<!-- Mensagens flash -->
<mtw:outMessage>
    <font color="blue"><mtw:out /></font>
</mtw:outMessage>

<!-- Verificação de autorização -->
<mtw:hasAuthorization groups="ADMIN, MASTER">
    Apenas admins veem isto
</mtw:hasAuthorization>

<!-- Requer autenticação para a página -->
<mtw:requiresAuthentication />

<!-- Requer autorização para a página -->
<mtw:requiresAuthorization groups="ADMIN" />

<!-- Condicional por propriedade -->
<mtw:propsIf test="feature_enabled" value="true">
    Conteúdo da funcionalidade aqui
</mtw:propsIf>
```

## Recursos

### Arquivos de Configuração
- **WEB-INF/classes/appManager.properties** - Propriedades padrão (todos os ambientes)
- **WEB-INF/classes/dev/appManager.properties** - Sobrescritas de desenvolvimento
- **WEB-INF/classes/prod/appManager.properties** - Sobrescritas de produção
- Defina ambiente com variável de sistema `ENV` (DEV, PROD, INT, QA, TEST)

### Estrutura do Application Manager
```java
public class AppManager extends ApplicationManager {

    @Override
    public void init(Context application) {
        // Inicializar configurações globais da aplicação
    }

    @Override
    public void loadFilters() {
        // Configurar filtros globais
        filter(new ValidationFilter());
        filter(new AuthenticationFilter());
    }

    @Override
    public void loadActions() {
        // Configurar actions e suas consequências
        action("/Hello", HelloAction.class, "hi")
            .on(SUCCESS, fwd("/jsp/hello.jsp"));
    }
}
```

### scripts/
Adicione scripts auxiliares aqui para tarefas comuns de automação.

### assets/
Adicione templates, boilerplate ou projetos exemplo aqui.

## Notas

- Esta skill foi gerada automaticamente a partir da documentação oficial
- Actions são instanciadas por requisição (nova instância a cada vez)
- Use **Stateful/Sticky Actions** para manter estado através de requisições
- Filtros podem modificar input/output antes e depois da execução da action
- A maioria das funcionalidades do framework são implementadas como filtros (reusáveis, baixo acoplamento)
- **POJO Actions** permitem zero acoplamento com o framework (sem extends/implements)
- Propriedades recarregam automaticamente baseadas na variável de ambiente ENV
- Debug Mode revela todos os internos (filtros, input/output, timing)
- Arquivos de referência preservam a estrutura e exemplos da documentação original
- Exemplos de código incluem detecção de linguagem para melhor syntax highlighting

## Atualização

Para atualizar esta skill com documentação atualizada:
1. Re-execute o scraper com a mesma configuração
2. A skill será reconstruída com as informações mais recentes
