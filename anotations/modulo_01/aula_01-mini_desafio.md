

# Mini Desafio Aula 01

## 🏗️ Anatomia de um Sistema (Clean Architecture)

Neste desafio, vamos decompor um sistema simples de **To-Do List** para entender onde cada peça do código deve morar. O segredo de uma boa arquitetura é: **O domínio nunca deve saber quem o chama, nem como os dados são salvos.**

---

### 1. As Camadas e suas Responsabilidades

Imagine o sistema como uma cebola. As camadas externas dependem das internas, mas o núcleo (Domínio) é totalmente isolado.

#### A. Controller (A Porta de Entrada)

* **Onde fica:** Camada de Interface/Adapters.
* **Função:** Conversar com o mundo externo (HTTP, CLI, Mobile).
* **O que ele faz:**
* Recebe a requisição.
* Extrai os dados (body, params).
* Chama o Caso de Uso.
* Retorna a resposta (JSON 200, 201, 400, etc.).



#### B. Use Case (O Gerente/Orquestrador)

* **Onde fica:** Camada de Aplicação.
* **Função:** Executar o fluxo de uma ação específica do usuário.
* **O que ele faz:**
* Busca os dados necessários.
* Aplica a lógica de fluxo (ex: "Se o usuário for VIP, permita mais tarefas").
* Coordena as entidades e os repositórios.



#### C. Domínio (O Coração/Regras de Negócio)

* **Onde fica:** Camada de Entidades.
* **Função:** Definir o que é o objeto e suas regras intrínsecas.
* **O que ele faz:**
* Valida se o título é válido.
* Garante que o estado da tarefa mude corretamente (ex: Pendente -> Concluída).
* **Não depende de nada** (nem de banco, nem de biblioteca de data).



#### D. Infra (O Detalhe Técnico)

* **Onde fica:** Camada de Infraestrutura.
* **Função:** Implementar as ferramentas que o sistema usa.
* **O que ele faz:**
* Persistência em banco de dados (SQL, NoSQL).
* Envio de e-mails.
* Logs.



---

### 2. O Fluxo de Execução (Exemplo: Concluir Tarefa)

Para consolidar, veja o caminho que a informação percorre:

1. **Controller:** Recebe `PATCH /tasks/1`.
2. **Use Case:** * Chama o `Repository` para buscar a tarefa `ID 1` no banco.
* Se a tarefa existir, chama o método `tarefa.concluir()` no **Domínio**.


3. **Domínio:** A tarefa verifica: "Eu já estou concluída?". Se não, muda seu status interno para `CONCLUIDA`.
4. **Use Case:** Pede ao `Repository` (Infra) para salvar o novo estado da tarefa.
5. **Controller:** Devolve um `200 OK` para o usuário.

---

### 3. Por que fazemos assim? (Trade-offs)

| Vantagem | Explicação |
| --- | --- |
| **Testabilidade** | Você consegue testar a regra de "Concluir Tarefa" sem precisar de um banco de dados real. |
| **Manutenibilidade** | Se você trocar o banco MySQL por MongoDB, você só mexe na camada de **Infra**. O resto do código nem percebe. |
| **Clareza** | Ao abrir a pasta `UseCases`, você lê as funcionalidades do negócio, não códigos de banco de dados. |

---

> **Dica de Ouro:** O Controller é "burro". O Caso de Uso é "coordenador". O Domínio é "especialista". A Infra é "ferramenta".

---

### Seguindo o padrão de **Clean Architecture**, aqui está como eu estruturaria esse projeto:

### Árvore de Arquivos: To-Do System

```text
src/
├── core/                         # O Coração do sistema
│   ├── domain/                   # Camada de Domínio (Entidades e Regras)
│   │   ├── entities/
│   │   │   └── task.ts           # Regras: "O que é uma tarefa?"
│   │   └── repositories/
│   │       └── task.repository.ts # Contratos (Interfaces)
│   │
│   └── use-cases/                # Camada de Aplicação (Ações do Usuário)
│       ├── create-task.ts        # Lógica: "Como criar uma tarefa?"
│       ├── list-tasks.ts         # Lógica: "Como listar tarefas?"
│       └── complete-task.ts      # Lógica: "Como concluir uma tarefa?"
│
├── infra/                        # Detalhes Técnicos e Externos
│   ├── database/                 # Implementações de Banco de Dados
│   │   └── prisma-task.repo.ts   # Código que realmente fala com o SQL
│   └── http/                     # Framework Web (Express, Fastify, etc)
│       ├── controllers/
│       │   └── task.controller.ts # Recebe o request e chama o use-case
│       └── routes.ts             # Definição das rotas da API
│
└── main.ts                       # Entry point (Onde tudo se conecta)

```

---

### Por que essa estrutura é poderosa?

1. **Grito de Negócio (Screaming Architecture):**
Ao abrir a pasta `use-cases`, você não vê "CRUD", você vê exatamente o que o sistema faz: *Criar*, *Listar* e *Concluir*. O código "grita" sua intenção.
2. **A "Parede" de Interfaces:**
Note que dentro de `domain` temos uma pasta `repositories`. Ali não fica o código que salva no banco, mas apenas uma **Interface** (um contrato).
* O **Use Case** usa a Interface.
* A **Infra** implementa a Interface.
Isso é o que chamamos de **Inversão de Dependência**.


3. **Facilidade de Testes:**
Se você quiser testar o `create-task.ts`, você não precisa de um banco de dados ligado. Você pode criar um "repositório fake" (Mock) que salva em memória, porque o Use Case depende apenas da interface.

### Como salvar nos seus estudos (aula1.md - Adendo)

Você pode adicionar este bloco ao seu arquivo markdown:


## 📁 Estrutura de Pastas (Organização)

A organização segue o princípio da **Independência Tecnológica**:

- **src/core/domain**: Onde definimos os objetos de negócio e os contratos (interfaces).
- **src/core/use-cases**: Onde implementamos as intenções do usuário (o fluxo).
- **src/infra**: Onde colocamos a "sujeira" técnica (bibliotecas, bancos, frameworks).

**Regra de Ouro:** A pasta `core` nunca pode importar nada da pasta `infra`. O conhecimento flui de fora para dentro.


