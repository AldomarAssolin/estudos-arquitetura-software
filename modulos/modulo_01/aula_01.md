
# Módulo 1 (Aula 1): Resumo geral da Arquitetura de Software

## 1) O que é arquitetura, de forma objetiva

Arquitetura é o **desenho das partes importantes** do sistema e suas relações, com foco em:

* **Evolução** (mudar sem quebrar tudo)
* **Manutenção** (entender rápido e corrigir rápido)
* **Confiabilidade** (não morrer em produção)
* **Escala** (de usuários e de times)
* **Segurança** (evitar “vazou sem querer”)

Arquitetura não é só “um diagrama bonito”. É o conjunto de decisões:

* Onde mora a regra de negócio?
* O que depende do quê?
* Como os dados fluem?
* Como eu deployo e opero?

## 2) Um mapa mental simples: Domínio vs Detalhes

A diferença entre um sistema saudável e um sistema triste geralmente é esta:

* **Regra de negócio (domínio)**: o que a empresa precisa fazer.
* **Detalhes**: banco, framework web, fila, biblioteca.

Sistema bem arquitetado: **domínio manda**, detalhes se adaptam.
Sistema ruim: framework manda e o domínio vira “script perdido”.

## 3) Coesão e acoplamento (os dois conceitos que mandam em tudo)

* **Coesão alta**: coisas que mudam juntas ficam juntas.
  Ex.: tudo relacionado a “Pedido” num mesmo módulo.
* **Acoplamento baixo**: módulos sabem o mínimo possível uns dos outros.
  Ex.: serviço de pedidos não precisa saber SQL nem detalhes do Postgres.

Se você só guardar isso, já evita 60% das tragédias.

## 4) Camadas (o básico que funciona)

Um modelo clássico para APIs:

* **API/Controllers**: recebe requisição, valida entrada, devolve resposta.
* **Aplicação/Use Cases**: orquestra o que deve acontecer (fluxo).
* **Domínio**: regra de negócio pura.
* **Infra**: banco, HTTP client, mensageria, etc.

A regra de ouro: **domínio não deveria depender de infra**.

---

## Exercícios práticos (curtos, pra hoje)

1. Pegue um sistema que você já fez (pode ser seu blog/API) e responda:

   * Quais partes são “domínio” e quais são “detalhe”?
   * Onde sua regra de negócio depende de framework/banco?

2. Mini exercício mental:

   * Se você trocasse o banco (MySQL → Postgres) ou o framework (Flask → FastAPI), **quais arquivos mudariam**?
   * Se a resposta é “quase tudo”, seu acoplamento está mandando em você.

---

## Mini-desafio (pra consolidar)

Escolha um caso simples e descreva (em texto mesmo):

* “Criar tarefa”
* “Listar tarefas”
* “Concluir tarefa”

E diga onde cada coisa deveria ficar:

* Controller?
* Use Case?
* Domínio?
* Infra?

---

## Leituras complementares (curtas e certeiras)

* **“Clean Architecture” (Robert C. Martin)**: ideia central das dependências apontando para dentro.
* **“Software Architecture: The Hard Parts” (Ford/Parnas?)**: bom para trade-offs e decisões (mais pra frente).
* Artigos sobre **C4 Model (Simon Brown)**: documentação sem enrolação.

(Se você curte português: dá pra achar bons resumos do C4 e Clean Architecture, mas os originais são os que menos te enganam.)

