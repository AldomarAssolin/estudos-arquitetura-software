## Visão geral do aprendizado guiado(GPT)

A arquitetura de software normalmente responde perguntas como:

* Onde ficam as **regras de negócio** e como eu protejo elas de detalhes (framework, banco, UI)?
* Como eu separo o sistema em partes sem virar um caos (camadas, módulos, bounded contexts)?
* Como eu **integro** serviços (REST, eventos, filas) sem acoplamento mortal?
* Como eu documento e comunico isso (C4, UML) sem desenhar “caixas inúteis”?
* Como eu escolho estilo arquitetural certo para o cenário (monólito modular vs microserviços vs serverless etc.)?

---

## Plano de estudos progressivo (com duração aproximada)

> Vou te passar em **etapas**. Duração é “realista para alguém que trabalha e estuda”, não é promessa de vida perfeita.

### Nível 1: Iniciante (4 a 6 semanas)

Objetivo: montar base forte para você projetar sistemas pequenos e médios sem bagunça.

**Módulo 1. Fundamentos e vocabulário**

* Camadas, módulos, componentes
* Coesão x acoplamento
* Separação de responsabilidades
* Dependência vs abstração
* O que é “arquitetura” na prática (decisões e trade-offs)

**Módulo 2. Estilos arquiteturais básicos e quando usar**

* Monolítica (e o que é um monólito decente: monólito modular)
* Client-Server, 3 camadas, N camadas
* Arquitetura em camadas “tradicional” (Controller-Service-Repository)

**Módulo 3. Princípios e boas práticas**

* SOLID na prática (especialmente SRP, DIP)
* Clean Code (o mínimo necessário, sem fanatismo)
* Testabilidade como critério arquitetural

**Entrega do nível:** uma API em Python com camadas bem separadas e testes, com documentação C4 simples.

---

### Nível 2: Intermediário (6 a 10 semanas)

Objetivo: começar a pensar como arquiteto “de verdade”: domínio, integração e evolução.

**Módulo 4. Arquiteturas “de domínio”: Hexagonal, Clean, Onion**

* Ports & Adapters (Hexagonal)
* Clean Architecture (camadas e dependências apontando para o domínio)
* Onion (variação do mesmo espírito)
* Como isso evita “framework dominando sua regra de negócio”

**Módulo 5. DDD essencial (sem virar seita)**

* Entidades, Value Objects, Aggregates
* Repositórios, serviços de domínio
* Bounded Context (onde mais gente erra)
* Linguagem ubíqua

**Módulo 6. Integração**

* REST bem feito (contratos, versionamento, erros)
* Mensageria e filas
* Eventos (event-driven) e idempotência
* Introdução a GraphQL e quando faz sentido

**Entrega do nível:** um sistema em Python com arquitetura hexagonal + um fluxo assíncrono via fila/evento (mesmo que simulado localmente).

---

### Nível 3: Avançado (8 a 12+ semanas)

Objetivo: tomar decisões grandes com segurança e lidar com escala organizacional e técnica.

**Módulo 7. Microserviços de verdade**

* Quando microserviços valem (spoiler: raramente no começo)
* Comunicação: sync vs async
* Banco por serviço, consistência eventual
* Observabilidade, tracing, retries, circuit breaker

**Módulo 8. CQRS e Event Sourcing (na dose certa)**

* Separar escrita/leitura
* Projeções e read models
* Quando isso resolve problema e quando só cria

**Módulo 9. Serverless e arquitetura na nuvem**

* Funções, triggers, filas, eventos
* Custos e limites
* Boas práticas (idempotência, cold start, observabilidade)

**Módulo 10. Documentação e governança**

* C4 completo (Contexto, Container, Component, Code)
* UML útil (sequência e componentes)
* ADR (Architecture Decision Records) para registrar decisões

**Entrega do nível:** um projeto com decisão arquitetural documentada (ADR), C4 completo e um desenho de integração realista.
