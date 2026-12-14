# CadastroRPG

API em Spring Boot para estudo de modelagem de personagens e itens de RPG com persistência em PostgreSQL.

O projeto usa JPA/Hibernate para representar personagens e seus itens. Atualmente, a API possui somente uma rota de boas-vindas; os recursos de cadastro e consulta ainda estão em desenvolvimento.

> [!WARNING]
> O banco está configurado com credenciais locais de desenvolvimento. Antes de executar ou publicar o projeto em outro ambiente, substitua usuário, senha e URL em `src/main/resources/application.properties`.

## Tecnologias

- Java 21
- Spring Boot 4.1.2
- Spring Web MVC
- Spring Data JPA / Hibernate
- PostgreSQL
- Maven Wrapper
- Lombok

## Requisitos

- JDK 21
- PostgreSQL acessível em `localhost:5432`
- Git

## Configuração do banco

Por padrão, a aplicação tenta conectar ao banco `cadastro_rpg` com usuário e senha `postgres`.

Crie o banco no PostgreSQL:

```sql
CREATE DATABASE cadastro_rpg;
```

Depois, ajuste as propriedades em `src/main/resources/application.properties` conforme seu ambiente:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/cadastro_rpg
spring.datasource.username=postgres
spring.datasource.password=postgres
```

A propriedade `spring.jpa.hibernate.ddl-auto=update` faz o Hibernate atualizar o esquema automaticamente. Ela pode ser útil em desenvolvimento, mas não é recomendada para produção sem uma estratégia de migração.

## Executando o projeto

Clone o repositório e acesse a pasta principal:

```bash
git clone https://github.com/Nicolas-rosa/CadastroRpg.git
cd CadastroRpg
```

Linux e macOS:

```bash
./mvnw spring-boot:run
```

Windows:

```bat
mvnw.cmd spring-boot:run
```

Com a aplicação iniciada, ela ficará disponível em `http://localhost:8080`.

## Endpoint disponível

| Método | Rota | Resposta |
| --- | --- | --- |
| `GET` | `/boasVindas` | `Essa é minha primeira mensagem nessa rota` |

Teste no terminal:

```bash
curl http://localhost:8080/boasVindas
```

## Modelo de dados

### Personagem

A entidade `PersonagemModel` representa um personagem e possui:

- identificador
- nome
- nível
- classe
- idade
- raça
- alinhamento
- aparência
- passado
- história
- lista de itens

A entidade usa a tabela `tb_cadastro`.

### Item

A entidade `ItensModel` representa um item e possui:

- identificador
- tier
- nome
- tipo
- dano mínimo
- dano máximo
- habilidades
- história
- personagem associado

A entidade usa a tabela `tb_itens`.

## Relacionamento

Um personagem pode possuir vários itens:

```text
Personagem 1 ---- N Itens
```

Na implementação, o relacionamento usa `@OneToMany` na entidade `PersonagemModel` e `@ManyToOne` na entidade `ItensModel`, com a chave estrangeira `personagem_id`.

## Estrutura principal

```text
src/
├── main/
│   ├── java/dev/castro/CadastroRpg/
│   │   ├── CadastroRpgApplication.java
│   │   ├── personagens/
│   │   └── itens/
│   └── resources/
│       └── application.properties
└── test/
    └── java/dev/castro/CadastroRpg/
```

## Testes

Execute os testes do projeto com:

```bash
./mvnw test
```

No Windows:

```bat
mvnw.cmd test
```

## Status do projeto

- [x] Configuração do Spring Boot
- [x] Integracao com PostgreSQL
- [x] Entidades JPA de personagem e item
- [x] Relacionamento entre personagem e item
- [x] Endpoint inicial de boas-vindas
- [ ] API CRUD para personagens
- [ ] API CRUD para itens
- [ ] Validações e tratamento de erros
- [ ] Testes automatizados do dominio e dos endpoints
