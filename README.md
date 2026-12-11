# CadastroRpg

Projeto de estudo de uma API Spring Boot para modelar personagens e itens de RPG com PostgreSQL. O código já contém entidades JPA para personagens e itens, incluindo o relacionamento entre eles; no momento, o único endpoint implementado é uma rota simples de boas-vindas.

> **Status:** protótipo em desenvolvimento. CRUD de personagens/itens e validações ainda não estão implementados. A configuração atual usa credenciais locais no arquivo `application.properties`; ajuste-as antes de executar em qualquer ambiente compartilhado.

## Tecnologias

- Java 21
- Spring Boot 4.1.2 e Spring Web MVC
- Spring Data JPA / Hibernate
- PostgreSQL
- Maven Wrapper

## Executar localmente

Requisitos: JDK 21 e uma instância PostgreSQL acessível em `localhost:5432`.

A configuração padrão em `src/main/resources/application.properties` espera o banco `cadastro_rpg` e usuário `postgres`. Ajuste a URL, o usuário e a senha conforme sua configuração local. Depois, na raiz do projeto:

```bash
./mvnw spring-boot:run
```

No Windows, use `mvnw.cmd spring-boot:run`.

## Endpoint disponível

| Método | Rota | Resposta |
| --- | --- | --- |
| `GET` | `/boasVindas` | Mensagem simples de boas-vindas |

Exemplo:

```bash
curl http://localhost:8080/boasVindas
```

## Modelo inicial

- `PersonagemModel`: nome, nível, classe, idade, raça, alinhamento, aparência e história.
- `ItensModel`: tier, nome, tipo, faixa de dano, habilidades e história.
- Um personagem pode estar associado a vários itens.

As entidades definem o modelo inicial, mas ainda não existe API CRUD para consultá-las ou alterá-las. A aplicação está configurada com `spring.jpa.hibernate.ddl-auto=update`; revise essa estratégia antes de usar em produção.