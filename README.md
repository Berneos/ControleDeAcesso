# Controle de Acesso — Java (desktop)

Aplicativo desktop em Java para controlar o acesso a um prédio comercial: cadastra pessoas e usuários, registra cada passagem por uma catraca e permite consultar e editar esses registros.

Foi feito em grupo no 2º ano do Ensino Médio Técnico em Informática. A versão seguinte, com API REST e várias instituições, é o [ControleDeAcessoTCC](https://github.com/Berneos/ControleDeAcessoTCC).

## Demonstração

Vídeo: https://streamable.com/0vdip6

## Funcionalidades

- Login de usuários, com distinção entre administrador e usuário comum
- Cadastro, edição e listagem de pessoas (com validação de CPF)
- Cadastro, edição e listagem de usuários
- Registro, edição e listagem de acessos (pessoa + usuário + catraca + data e hora)

## Tecnologias

- Java 23 (compilado com `--enable-preview`)
- Java Swing (telas feitas no editor visual do NetBeans)
- Hibernate 6 (JPA)
- MySQL
- Maven

## Estrutura

```text
src/main/java/
  com/mycompany/controledeacesso/ControleDeAcesso.java   ponto de entrada
  models/        entidades (Acesso, Catraca, Pessoa, Usuario) e validador de CPF
  controllers/   HibernateUtil e DAOs de usuário e pessoa
  repository/    DAOs de acesso, catraca e pessoa
  views/         telas Swing
src/main/resources/
  hibernate.cfg.xml   configuração da conexão com o banco
banco.sql             comandos SQL usados durante o desenvolvimento
```

## Como executar

### Pré-requisitos

- JDK 23
- MySQL rodando em `localhost:3306`

### 1. Banco de dados

Crie o banco:

```sql
CREATE DATABASE controle_acesso;
```

Ajuste o usuário e a senha do MySQL em `src/main/resources/hibernate.cfg.xml` e em `ControleDeAcesso.java`. Ao iniciar, o Hibernate cria as tabelas automaticamente.

### 2. Compilar e rodar

```bash
./mvnw package
java --enable-preview -jar target/ControleDeAcesso-1-jar-with-dependencies.jar
```

No Windows, use `mvnw.cmd package`. Também dá para abrir a pasta como projeto Maven no NetBeans e rodar por lá.

### 3. Primeiro acesso

O aplicativo não tem tela de cadastro de catracas, e o login exige um usuário que já exista no banco. Depois da primeira execução, quando as tabelas já existirem, crie os dados iniciais direto no MySQL:

```sql
USE controle_acesso;
INSERT INTO tbcatraca (CatracaNome) VALUES ('Catraca 1');
INSERT INTO tbusuario (Nome, Usuariio, Senha, isAdmin) VALUES ('Administrador', 'admin', 'admin', true);
```

Depois entre com o usuário `admin` e a senha `admin`.

## Aprendizados

- Mapeamento objeto-relacional com Hibernate, incluindo relações `ManyToOne`
- Interfaces gráficas com Swing (`JTable`, `JComboBox`, `JTextField`)
- Separação em camadas (modelos, acesso a dados e telas)
- Validação de dados e tratamento de erros
- Manipulação de datas com `LocalDateTime` e `DateTimeFormatter`

## Limitações conhecidas

As senhas ficam no banco em texto puro, e os dados de conexão estão fixos no código. Isso é aceitável para um projeto escolar, mas não para uso real.

## Autores

- [@Berneos](https://github.com/Berneos)
- [@Danieu1706](https://github.com/Danieu1706)
- [@Igor-R-L-Santos](https://github.com/Igor-R-L-Santos)
- [@Tonho11](https://github.com/Tonho11)
