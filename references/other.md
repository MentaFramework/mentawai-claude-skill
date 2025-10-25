# Mentaway - Other

**Pages:** 6

---

## Mentawai - Full-stack, action-based, MVC open-source Java web framework.

**URL:** http://localhost:8383/mtw/Page

**Contents:**
- Introdução
  - Notícias
  - Menu
  - Informações Gerais
  - Básico
  - Funcionalidades
  - Extra
  - About

Mentawai é um framework web full-stack, action-based, MVC e open-source em Java criado em Junho de 2005. Desde então ele tem sido fiel à sua filosofia que é oferecer uma solução simples de alto nível para o desenvolvimento de aplicações web sem XML e Annotations, usando uma configuração programática centralizada para preparar e ligar todas as partes de uma aplicação web. Ele suporta inteiramente o princípio KISS utilizando altos níveis de abstração para exterminar qualquer complexidade. Se você não for capaz de entender ou utilizar qualquer funcionalidade do framework a culpa é do framework e não sua.

Uma das principais características do Mentawai é a sua abordagem full-stack, ou seja, você não precisa utilizar nenhum outro framework para implementar as funcionalidades recorrentes de toda aplicação web. Tudo é abstraído e fornecido pelo framework de uma maneira integrada, simples de entender e fácil de utilizar. Essa é a mesma abordagem utilizada por outros frameworks como o Ruby on Rails, Play e Riffe.

Por incentivar uma configuração programática via código Java, o Mentawai elimina a famosa programação em XML ou a Annotations Programming (também conhecida como Annotationmania) bastante comum na maioria dos frameworks Java. O Mentawai foi o primeiro framework web em Java a seguir esse caminho ainda em 2005.

Resumindo, o Mentawai oferece: Uma solução full-stack (completa) pra desenvolvimento web, desde IoC (Inversão de Controle), passando por autenticação, acesso a banco de dados, envio de email, validação, tags da camada de visão, Ajax, etc. Dedicação completa ao princípio KISS. Se não for simples e fácil então há um erro no sistema. Uma abordagem programática para a configuração, o que não significa que não haja convenções e padrões para tudo. Alta produtividade com prazer no desenvolvimento de aplicações web, para que você possa focar no seu projeto sem que o framework te atrapalhe. Experimente agora mesmo! Clique aqui!

Experimente agora mesmo! Clique aqui!

Versão 2.5.4 liberada. Você pode fazer o download aqui.

---

## Mentawai - Quick Start

**URL:** http://localhost:8383/mtw/Page/QuickStart.html

**Contents:**
- Quick Start

Nós recomendamos que você utilize o Maven para que você possa rodar e testar a sua aplicação facilmente com o plugin do Jetty. Você pode clicar aqui para consultar e baixar um arquivo pom.xml que você pode utilizar para fazer o build da aplicação abaixo. Ou, se você preferir não usar o Maven, você pode clicar aqui para baixar o arquivo mentawai-all.jar completo que você deve colocar dentro do diretório WEB-INF/lib da sua aplicação. Você também pode baixar todo o código-fonte da aplicação do repositório do subversion:

Clone o repositório: git clone https://github.com/MentaFramework/mentawai-examples

Verifique o diretório HelloMenta para referência

Configurando o web.xml da sua aplicação para utilizar o Mentawai:

Na linha selecionada acima você deve indicar o nome completo da sua classe que é o application manager. Mais abaixo você irá escrevê-la.

O Mentawai usa a interface Input e a interface Output para obter dados do request e enviar informações de volta para o browser pelo response. Como você verá, muitas outras coisas podem ser feitas por essas interfaces principais.

Escreva o application manager:

A action vai responder por requisições feitas na URL /Hello.hi.mtw, a implementação está em HelloAction.class e o método que será utilizado será o hi().

/src/main/webapp/jsp/index.jsp:

/src/main/webapp/jsp/hello.jsp:

Note que as tags de visão do Mentawai te ajudam com os formulários HTML e todo o resto. Devido ao fato dessas tags serem totalmente integradas ao framework, elas são muito mais simples e limpas que JSTL por exemplo.

Se você estiver utilizando o Maven, você pode executar:

Caso contrário faço o deploy da aplicação no servidor de sua preferência.

Estrutura do projeto:

**Examples:**

Example 1 (java):
```java
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns="http://java.sun.com/xml/ns/javaee" xmlns:web="http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
	xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
	id="WebApp_ID" version="2.5">
	
	<!-- Override default start page -->
	<welcome-file-list>
		<welcome-file>/jsp/index.jsp</welcome-file>
	</welcome-file-list>
	

	<!-- The Mentawai controller -->
	<servlet>
		<servlet-name>Controller</servlet-name>
		<servlet-class>org.mentawai.core.Co
...
```

Example 2 (java):
```java
package org.hellomenta.action;

import org.mentawai.core.BaseAction;

public class HelloAction extends BaseAction {
	
	public String hi() {
		String msg = input.getString("msg");
		if (isEmpty(msg)) {
			msg = "Why you did not type anything?";
		}
		output.setValue("msg", msg);
		return SUCCESS;
	}
}
```

Example 3 (java):
```java
package org.hellomenta;

import org.hellomenta.action.HelloAction;
import org.mentawai.core.ApplicationManager;

public class AppManager extends ApplicationManager {

	@Override
	public void loadActions() {
		
		action("/Hello", HelloAction.class, "hi")
			.on(SUCCESS, fwd("/jsp/hello.jsp"));
		
	}
	
}
```

Example 4 (xml):
```xml
<%@page pageEncoding="UTF-8" %>
<%@ page contentType="text/html; charset=UTF-8"%>
<%@taglib prefix="mtw" uri="http://www.mentaframework.org/tags-mtw/"%>
 
<html>
<body>
<mtw:form action="Hello.hi.mtw" method="post">
  Type something: <mtw:input type="text" name="msg" size="30" maxlength="30" />
  <input type="submit" value="Go!" />
</mtw:form>
</body>
</html>
```

---

## Mentawai - Downloads

**URL:** http://localhost:8383/mtw/Page/Downloads.html

**Contents:**
  - Downloads

Último jar com todas as dependências: mentawai-all-2.5.4.jar Último jar sem dependências: mentawai-2.5.4.jar Último jar com o código-fonte: mentawai-sources-2.5.4.jar Último jar com o javadoc: mentawai-javadoc-2.5.4.jar Arquivo war com a aplicação de referência (código-fonte incluído): menta-1.2.4.war Arquivo war com a aplicação de referência (código-fonte incluído): mentaservice-1.0.1.war (with service layer) Você também pode utilizar o maven

Último jar sem dependências: mentawai-2.5.4.jar

Último jar com o código-fonte: mentawai-sources-2.5.4.jar

Último jar com o javadoc: mentawai-javadoc-2.5.4.jar

Arquivo war com a aplicação de referência (código-fonte incluído): menta-1.2.4.war

Arquivo war com a aplicação de referência (código-fonte incluído): mentaservice-1.0.1.war (with service layer)

Você também pode utilizar o maven

---

## Mentawai - Subversion

**URL:** http://localhost:8383/mtw/Page/Subversion.html

**Contents:**
  - Github
  - Subversion (OLD)

git clone https://github.com/MentaFramework/mentawai

git clone https://github.com/MentaFramework/mentawai

Você pode fazer o checkout do projeto através do repositório do subversion. Para tal use o comando abaixo: svn co http://soliveirajr.com/svn/mentawai/trunk Mentawai Você também pode consultar o código-fonte online através do websvn.

svn co http://soliveirajr.com/svn/mentawai/trunk Mentawai

Você também pode consultar o código-fonte online através do websvn.

---

## Mentawai - Equipe do Projeto

**URL:** http://localhost:8383/mtw/Page/Team.html

**Contents:**
  - Equipe do Projeto
    - Membros Anteriores

Sergio Oliveira Jr. ( Autor ) ( LinkedIn ) ( sergio.oliveira.jr at gmail.com ) Robert Willian ( robertwgil at gmail.com ) Ricardo Rufino Helio Frota Fernando Boaglio

Rubem Azenha Marvin Herman Froeder Alex Fortuna Leiber Wallace Davi Carneiro

---

## Mentawai - Maven

**URL:** http://localhost:8383/mtw/Page/Maven.html

**Contents:**
  - Maven

You can use MentaQueue with maven by including the following dependency in you pom.xml: <dependency> <groupId>me.soliveirajr</groupId> <artifactId>mentawai</artifactId> <version>2.5.4</version> </dependency>

**Examples:**

Example 1 (xml):
```xml
<dependency>
        <groupId>me.soliveirajr</groupId>
        <artifactId>mentawai</artifactId>
        <version>2.5.4</version>
    </dependency>
```

---
