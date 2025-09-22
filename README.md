# Sistema de Login Seguro com Spring Boot e MongoDB

Este projeto implementa um sistema de login seguro utilizando **Spring Boot**, **Spring Security** e **MongoDB Atlas** para armazenamento de dados.  
O sistema inclui controle de acesso baseado em funções (RBAC) com dois níveis: **ADMIN** e **USER**.

---

## Características

- Autenticação de usuários com Spring Security  
- Criptografia de senhas com BCrypt  
- Persistência de dados com MongoDB Atlas  
- Controle de acesso baseado em funções (ADMIN/USER)  
- Interface de usuário responsiva com Thymeleaf  
- Validação de formulários server-side e client-side  

---

## Requisitos

- **Java 17** ou superior  
- **Maven 3.6** ou superior  
- Conexão com internet (para acessar o MongoDB Atlas)  

---

## Configuração do MongoDB Atlas

O sistema utiliza **MongoDB Atlas** como banco de dados.  
A string de conexão já está configurada no arquivo `application.properties`, mas você pode alterá-la para sua própria instância:

1. Crie uma conta em [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)  
2. Crie um novo cluster  
3. Configure um usuário de banco de dados com permissões de leitura/escrita  
4. Obtenha a string de conexão  
5. Substitua no arquivo `application.properties`:  

```properties
spring.data.mongodb.uri=sua-string-de-conexao
spring.data.mongodb.database=seu-banco-de-dados
Executando a Aplicação
Usando Maven
bash
Copiar código
mvn spring-boot:run
Usando Java (via JAR)
bash
Copiar código
mvn clean package
java -jar target/nome-do-arquivo.jar
Usando o NetBeans
Abra o NetBeans

Vá em File > Open Project e selecione a pasta do projeto

Clique com o botão direito no projeto e selecione Run

O NetBeans utilizará o Maven embutido para compilar e executar a aplicação

Acessando a Aplicação
Após iniciar a aplicação, acesse no navegador:

http://localhost:8080/

Usuários Padrão
Um usuário administrador é criado automaticamente na primeira execução:

Username: admin

Senha: admin123

Função: ADMIN

Qualquer usuário que se registrar pela interface terá a função USER por padrão.

Estrutura do Projeto
bash
Copiar código
src/main/java/com/example/loginsystem/   # Código-fonte Java
 ├── config/                             # Configurações (MongoDB, Spring Security)
 ├── controller/                         # Controladores MVC
 ├── dto/                                # Objetos de Transferência de Dados
 ├── model/                              # Entidades do domínio
 ├── repository/                         # Interfaces para acesso ao banco de dados
 └── service/                            # Lógica de negócios

src/main/resources/                      # Recursos
 ├── templates/                          # Templates Thymeleaf
 ├── static/                             # Recursos estáticos (CSS, JS)
 └── application.properties              # Configurações da aplicação
Integração com MongoDB Atlas
O projeto utiliza MongoDB Atlas como serviço de banco de dados na nuvem. Principais benefícios:

Não é necessário instalar ou configurar o MongoDB localmente

Escalabilidade sob demanda

Alta disponibilidade com clusters replicados

Backups automáticos

A integração é feita com Spring Data MongoDB, que fornece uma API simples para operações CRUD sem necessidade de interações diretas com o MongoDB.

Segurança
Senhas armazenadas com hash BCrypt

Proteção contra CSRF implementada

Sessões gerenciadas pelo Spring Security

Rotas protegidas com base em funções de usuário
