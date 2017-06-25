## Configurações
1. [Configurar variável JAVA_HOME](#configVarJavaHome)
1. [Configurar variável MAVEN_HOME](#configVarMavenHome)
1. [Configurar Tomcat](#configTomcat)
1. [Configurar Maven](#configMaven)
1. [Configurar MySql](#configMySql)

<a name="configVarJavaHome">Configurar a variável JAVA_HOME</a>
--------------------------------------------------------------------
Clique com o botão direito em **Computador** > **Propriedades** > **Configurações avançadas do sistema** > (aba Avançado) **Variáveis de Ambiente**

* Crie a variável de sistema **JAVA_HOME** informando o nome e o diretório de instalação.
![java-home](https://user-images.githubusercontent.com/219049/27518235-8c6c5a0e-59b1-11e7-9862-ab65081e387f.png)

* Adicione **%JAVA_HOME%\bin** na variável **Path**.

![path](https://user-images.githubusercontent.com/219049/27518331-a3d5d042-59b3-11e7-9759-61022ceaa850.png)

* Informe **%JAVA_HOME%\lib\tools.jar** na variável **CLASSPATH**

![class-path](https://user-images.githubusercontent.com/219049/27518376-e3e3b626-59b4-11e7-948a-a3464d5ddbf8.png)

<a name="configVarMavenHome">Configurar a variável MAVEN_HOME</a>
-----------------------------------------------------------------
Clique com o botão direito em **Computador** > **Propriedades** > **Configurações avançadas do sistema** > (aba Avançado) **Variáveis de Ambiente**

* Crie a variável de sistema **MAVE_HOME** informando o nome e o diretório de instalação.

![maven-home](https://user-images.githubusercontent.com/219049/27518481-5a93ca84-59b7-11e7-936c-c81e13b57fff.png)

* Adicione **;%MAVEN_HOME%\bin** na variável **Path**.

![path-maven-home](https://user-images.githubusercontent.com/219049/27518486-836bd3e8-59b7-11e7-92c9-a9c56bee14c7.png)

<a name="configTomcat">Configurar Tomcat</a>
--------------------------------------------
Edite o arquivo **C:\apache-tomcat-9.0.0.M21\conf\tomcat-users.xml** e adicione as seguintes linhas:
```
  <role rolename="tomcat"/>
  <role rolename="role1"/>
  <role rolename="manager-script"/>
  <role rolename="manager-gui"/> 
  <user username="tomcat" password="tomcat" roles="tomcat,manager-script,manager-gui"/>
  <user username="both" password="<must-be-changed>" roles="tomcat,role1"/>
  <user username="role1" password="<must-be-changed>" roles="role1"/>
```
<a name="configMaven">Configurar Maven</a>
------------------------------------------
Edite o arquivo **C:\apache-maven-3.5.0\conf\settings.xml** e adicione os dados para acesso ao servidor tomcat
```
  <servers>
    <server>
      <id>TomcatServer</id>
      <username>tomcat</username>
      <password>tomcat</password>
    </server>
  </servers>
``` 

<a name="configMySql">Configurar MySql</a>
------------------------------------------
Execute os comandos para criar o banco de dados e o usuário **xy_inc**.

```
CREATE DATABASE xy_inc CHARACTER SET utf8;
CREATE USER 'xy_inc'@'localhost' IDENTIFIED BY 'xy_inc';
GRANT ALL PRIVILEGES ON xy_inc.* TO 'xy_inc'@'localhost';
```


