# DECISÕES DE PROJETO

**Autor:** Eudes de Oliveira Rocha  
**Matrícula:** 39526798  
**Disciplina:** Projeto de Programação  
**Professor:** Amaury Nogueira Neto  

---

## 1. Decisões Arquiteturais

### 1.1 Arquitetura em Camadas (Controller → Service → Repository)

**Decisão:** Separar o projeto em camadas bem definidas.

**Por quê:**  
Na versão anterior, toda a lógica estava concentrada na classe `Main.java`. Isso tornava o código difícil de manter e testar. A separação em camadas garante que cada classe tenha uma única responsabilidade:

| Camada         | Responsabilidade                                      |
|----------------|-------------------------------------------------------|
| `Controller`   | Receber requisições HTTP e retornar respostas JSON    |
| `Service`      | Conter as regras de negócio (depósito, saque, etc.)  |
| `Repository`   | Acessar e persistir dados no banco de dados           |
| `Model`        | Representar as entidades do sistema                  |
| `DTO`          | Transferir dados entre camadas sem expor entidades   |

---

### 1.2 Banco de Dados SQLite

**Decisão:** Usar SQLite como banco de dados.

**Por quê:**  
- Não requer instalação de servidor externo (MySQL, PostgreSQL, etc.)
- O banco inteiro fica em um único arquivo (`banco.db`) na raiz do projeto
- Ideal para projetos acadêmicos e prototipagem
- Integra facilmente com Spring Data JPA via `sqlite-jdbc`

**Trade-off aceito:**  
SQLite não é recomendado para produção com alto volume de acessos simultâneos, mas para este contexto acadêmico é a escolha mais prática.

---

### 1.3 Herança SINGLE_TABLE para Conta

**Decisão:** Usar `@Inheritance(strategy = InheritanceType.SINGLE_TABLE)` para `ContaCorrente` e `ContaPoupanca`.

**Por quê:**  
- Uma única tabela `contas` armazena todos os tipos de conta
- Uma coluna discriminadora (`tipo`) diferencia `CORRENTE` de `POUPANCA`
- Mais simples e com melhor desempenho em consultas do que `JOINED` ou `TABLE_PER_CLASS`
- Evita JOINs desnecessários para operações simples como listar contas

---

### 1.4 DTOs (Data Transfer Objects)

**Decisão:** Criar DTOs separados das entidades JPA.

**Por quê:**  
- Evita expor campos internos das entidades (ex: `id`, listas de JPA) diretamente na API
- Permite controlar exatamente o que entra e o que sai de cada endpoint
- Desacopla a camada de persistência da camada de apresentação
- `ContaResponseDTO` calcula o tributo na resposta sem alterar a entidade

---

### 1.5 Frontend como SPA servida pelo Spring Boot

**Decisão:** Criar o frontend em HTML/CSS/JS puro dentro de `src/main/resources/static/`.

**Por quê:**  
- O Spring Boot serve arquivos estáticos automaticamente dessa pasta
- Não requer servidor adicional (Nginx, Apache, etc.)
- Comunicação via Fetch API com a API REST na mesma origem (`localhost:8080`)
- Evita problemas de CORS por estar no mesmo servidor

---

### 1.6 DataLoader para o Gerente Padrão

**Decisão:** Usar `CommandLineRunner` para inserir o gerente na primeira execução.

**Por quê:**  
- Garante que o sistema sempre tenha um gerente cadastrado ao iniciar
- Evita erro de "gerente não encontrado" ao tentar autenticar
- Verifica se já existe antes de inserir (idempotente)

---

### 1.7 Manutenção do Código Legado (Console)

**Decisão:** Manter as classes originais em `br.com.banco.contas` sem deletá-las.

**Por quê:**  
- Preserva a evolução do projeto (evidência do trabalho anterior)
- As classes antigas não têm anotações Spring, então não interferem no novo sistema
- Demonstra a evolução de uma arquitetura monolítica para uma arquitetura em camadas

---

## 2. Localização dos Arquivos Principais

```
C:\Users\rocha\IdeaProjects\Banco\
│
├── DECISOES.md                        ← este arquivo
├── README.md                          ← documentação geral
├── pom.xml                            ← dependências Maven
├── banco.db                           ← banco de dados SQLite (gerado ao rodar)
│
└── src\main\java\br\com\banco\
    ├── contas\
    │   └── BancoApiApplication.java   ← entry point Spring Boot
    ├── model\                         ← entidades JPA
    ├── repository\                    ← acesso a dados
    ├── service\                       ← regras de negócio
    ├── controller\                    ← endpoints REST
    ├── dto\                           ← objetos de transferência
    └── config\
        └── DataLoader.java            ← seed do banco
```
