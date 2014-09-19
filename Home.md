Documentação para instalação do portal web da RNP.

O código da aplicação está em `https://github.com/mconf-rnp/mconf-web/tree/branch-v2`, que é uma versão customizada do original em `https://github.com/mconf/mconf-web/tree/branch-v2`.

## Instalação

Seguir o guia padrão de instalação do Mconf-Web que está [nesta página](https://github.com/mconf/mconf-web/wiki/Mconf-Web-Deployment-Manual-v2), observando o seguinte:

* Na [seção 3](https://github.com/mconf/mconf-web/wiki/Mconf-Web-Deployment-Manual-v2#3-download-the-application), baixar a aplicação do endereço `git://github.com/mconf-rnp/mconf-web.git`.
* Ainda na seção 3, no lugar de `git checkout v0.7`, utilizar o comando: `git checkout branch-v2`.
  * Nota: a última versão deste portal estará sempre no branch `branch-v2`!

## Instalação e configuração shibboleth

1. Habilitar SSL/HTTPS: [ver manual](https://github.com/mconf/mconf-web/wiki/Mconf-Web-SSL).
2. Habilitar o Shibboleth no servidor: [ver manual](https://github.com/mconf/mconf-web/wiki/Mconf-Web-Shibboleth).

Algumas configurações do Shibboleth devem ser adaptadas pra federação da RNP.

1. Restringir o acesso para algumas instituições. Edite o arquivo `/etc/shibboleth/attribute-policy.xml` e adicione o seguinte bloco dentro da tag `afp:AttributeFilterPolicy`, logo acima da tag `<afp:AttributeRule attributeID="*">`:

    ```xml
<afp:AttributeRule attributeID="Shib-eduPerson-eduPersonPrincipalName">
    <afp:PermitValueRule xsi:type="AttributeScopeRegex" regex="^rnp\.br$" />
</afp:AttributeRule>
    ```

2. Gerar um novo certificado pro Shibboleth:

    ```bash
sudo shib-keygen -y 3 -h mconf.rnp.br -e https://mconf.rnp.br/shibboleth
    ```

    Isso irá gerar os arquivos `/etc/shibboleth/sp-cert.pem` e `/etc/shibboleth/sp-key.pem`. Em seguida, edite a seguinte tag no arquivo `/etc/shibboleth/shibboleth2.xml`:

    ```xml
<CredentialResolver type="File" key="sp-key.pem" certificate="sp-cert.pem"/>
    ```

    O conteúdo do certifcado `sp-cert.pem` é o que deve ir dentro do arquivo de metadados que será incluído nos metadados da federação.

3. No arquivo `/etc/shibboleth/shibboleth2.xml`, modifique a propriedade `backingFilePath` da tag `MetadataProvider` para `cafe-metadata.xml` (sem o path `/etc/shibboleth/` que costuma ter).


Veja mais abaixo as configurações que deve feitas no portal para o Shibboleth.

## Configuração inicial

Após instalar a aplicação, acessar o endereço `/login` da mesma (e.g. `http://mconf.rnp.br/login`) e logar com o usuário admin padrão:

* Username: `admin`
* Senha: `admin`

Após entrar com a conta `admin`, a senha deste usuário pode ser modificada acessando a página "account".

Acessar a página de configuração da aplicação (mais detalhes [aqui](https://github.com/mconf/mconf-web/wiki/Mconf-Web-Configuring-the-Website-v2)) para configurar os campos abaixo. Alguns desses campos requerem que a aplicação seja reiniciada para serem aplicados. Para reiniciar a aplicação veja [esta página](https://github.com/mconf/mconf-web/wiki/Mconf-Web-Deployment-Manual-v2#restart).

Configurações básicas:

* Application Domain: colocar o domínio atribuído ao site, e.g. `mconf.rnp.br`
* Language: `pt-br`
* Requerer que administradores aceitem novas contas: *--marcar--*

Para a autenticação Shibboleth:

Configurações do SMTP para utilizar uma **conta do Gmail** (normalmente a maneira mais fácil de testar o envio de emails inicialmente):

* SMTP login: *--email e.g. rnp@gmail.com--*
* SMTP password: *--senha--*
* SMTP server: `smtp.gmail.com`
* SMTP domain: `gmail.com`
* SMTP port: `587`
* Use TLS in SMTP: *--marcar--*
* Auto start TLS in SMTP: *--marcar--*
* SMTP authentication type: `plain`
* SMTP sender: *--email e.g. rnp@gmail.com--*

Configurações do SMTP para utilizar um **servidor de emails da RNP**:

* SMTP login: *--deixar em branco--*
* SMTP password: *--deixar em branco--*
* SMTP server: `smtpapp.rnp.br`
* SMTP domain: `rnp.br`
* SMTP port: *--deixar em branco--*
* Use TLS in SMTP: *--não marcar--*
* Auto start TLS in SMTP: *--não marcar--*
* SMTP authentication type: *--deixar em branco--*
* SMTP sender: *--email e.g. mconf-se@rnp.br--* (ou outro)

Configurações do Shibboleth:

* Shibboleth: Enable: *--marcar--*
* Shibboleth: Field for email: `inetOrgPerson-mail`
* Shibboleth: Field for name: `inetOrgPerson-cn`
* Shibboleth: Field for principal name: `Shib-eduPerson-eduPersonPrincipalName`
* Shibboleth: Field for login: *--deixar em branco--*
* Shibboleth: Environment variables:

    ```
    inetOrgPerson-.*
    shib-.*
    ```

Configurações do LDAP (_nota: informações temporárias utilizadas em desenvolvimento, ainda não em produção_):

* LDAP: Enable authentication: *--marcar--*
* LDAP: Server IP or domain: `200.143.193.85`.
* LDAP: Server port: `636`
* LDAP: Full DN for the user: `uid=app.ufrgs.w,ou=APLICACOES,dc=homolog,dc=rnp`
* LDAP: User password: *--consultar admin--*
* LDAP: Full DN for UsersTreebase: `ou=UFRGS,ou=RNP,dc=homolog,dc=rnp`
* LDAP: Field to obtain the username: `uid`
* LDAP: Field to obtain the user's email: `mail`
* LDAP: Field to obtain the user's full name: `cn`

Na aba "BigBlueButton", haverá um servidor de web conferência já pré-cadastrado. Modifcar as configurações deste servidor para:

* Name: `Default Server`
* URL: `http://mconf-lb.rnp.br/bigbluebutton/api`
* Security Salt: *--consultar admin--*
* Version: `0.8`
* String ID: `default-server`

## Atualização de versão

Atualizar a versão do software (baixar nova versão do branch `branch-v2`):

```bash
cd ~/mconf-web/current
git fetch origin
git checkout branch-v2
git pull origin branch-v2
```

Atualizar as dependências:

```bash
git submodule update
bundle install --without=development test
```

Migrar o banco de dados:

```bash
bundle exec rake db:migrate RAILS_ENV=production
```

Atualizar a crontab:

```bash
bundle exec whenever --update-crontab mconf-web --set environment=production --roles db
```

Mais detalhes sobre as versões do portal estão abaixo. Para o Mconf-Web base, changelog e road map estão [neste link](https://github.com/mconf/mconf-web/wiki/Mconf-Web-RoadMap).

Por fim, **reiniciar o servidor**. Instruções [nesta página](https://github.com/mconf/mconf-web/wiki/Mconf-Web-Deployment-Manual-v2#restart).


## Changelog

* [[Versão em produção|Changelog:-versão-em-produção]]
* [[Versão em homologação|Changelog:-versão-em-homologação]]