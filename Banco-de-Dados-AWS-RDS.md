# Integração com Amazon RDS para Banco de Dados PostgreSQL

## Objetivo

Utilizei o serviço **Amazon RDS (Relational Database Service)** para hospedar um banco de dados PostgreSQL online, facilitando a persistência e recuperação dos dados da aplicação.

## Passos Seguidos

### 1. Criação da Instância do Banco de Dados PostgreSQL no Amazon RDS

O primeiro passo foi criar a instância de banco de dados PostgreSQL no **Amazon RDS**. Para isso, realizei os seguintes passos:

- Acesse o [Amazon RDS Dashboard](https://console.aws.amazon.com/rds/).
- Selecionei **Create Database** e escolhi o banco de dados **PostgreSQL**.
- Defini as configurações iniciais, como nome da instância, tipo de instância, e configurações de rede.
- Após configurar a instância, o Amazon RDS gerou um **endpoint** para acessar o banco de dados de forma remota.

### 2. Configuração de Segurança

Com a instância criada, configurei a segurança do banco de dados:

- **Grupo de segurança**: Adicionei regras no grupo de segurança para permitir conexões de IPs específicos ou da minha aplicação hospedada em outra instância.
- **Acesso via usuário e senha**.
- **Backup e recuperação**: Backup automático e a recuperação pontual, garantindo a integridade dos dados.

### 3. Conexão com a Aplicação

Com a instância do banco de dados configurada, conectei a aplicação com o banco de dados **PostgreSQL**. Utilizei as informações fornecidas pelo RDS, como o **endpoint**, o **usuário** e a **senha** configurados na instância. A aplicação foi configurada para fazer requisições ao banco de dados, como inserção e leitura de dados, utilizando a biblioteca de conexão com PostgreSQL.

O código no arquivo application.properties será semelhante a:

```java
String url = "jdbc:postgresql://<endpoint>:<port>/<database_name>";
String user = "<db_user>";
String password = "<db_password>";

Connection connection = DriverManager.getConnection(url, user, password);
