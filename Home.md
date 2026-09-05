# Bem-vindo ao espaço do Projeto Shifu da equipe Ctrl Alt Del!

- Aqui na página inicial você terá uma visão ampla de todo o projeto e seu andamento.
- Acesse as seções abaixo para os registros detalhados:

  - [Requisitos do Produto](Requisitos-do-Produto)
  - [Backlog do Produto](Backlog-do-Produto)
  - [Arquitetura do Sistema](Arquitetura-do-Sistema)
  - [Critérios de Aceitação Gerais (DoR / DoD)](Criterios-de-Aceitacao-Gerais)
  - [Perguntas ao Parceiro (GSW)](Perguntas-ao-Parceiro)
  - [Sprint Reviews e Retrospectivas](Sprint-Reviews)

---

## Visão geral do produto

| | |
| --- | --- |
| 🗓️ **Data prevista para entrega** | _a definir_ |
| 🟡 **Status do documento** | Em planejamento — Sprint 1 inicia na próxima semana |
| 🧩 **Case de validação (Sprint 1)** | **Lógica de Programação** |

## Links rápidos

| | |
| --- | --- |
| 🎨 **Designs** | _a definir_ |
| 🗃️ **Backlog (Jira)** | _a definir_ |
| 💻 **Repositórios** | https://github.com/CtrI-Alt-Del |

---

## Status

**Planejamento — Sprint 1 ainda não iniciada**

| Sprint | Período | Status |
| --- | --- | --- |
| Planejamento | Set/2026 | 🟡 Em andamento |
| Sprint 1 | A definir | ⚪ Não iniciada |

---

## 🎯 Objetivo

Desenvolver um **Coach Inteligente Gamificado** — um mentor adaptativo que acompanha o usuário desde a identificação do seu ponto de partida até a evolução dentro de uma habilidade escolhida, utilizando estratégias de Processamento de Linguagem Natural (PLN) e Inteligência Artificial de forma consciente, considerando limites de uso e disponibilidade da IA.

A solução deve ser validada em pelo menos um contexto real (case de validação), mas o núcleo do produto deve ser adaptável a outros domínios sem reconstrução completa.

## 🤔 Premissas

- O núcleo do produto (skills, competências, jornada, progresso, gamificação) deve ser desacoplado do domínio escolhido como case de validação.
- Regras determinísticas (XP, níveis, progresso, conquistas) rodam na própria aplicação — a IA não é responsável por elas.
- A aplicação deve continuar funcional mesmo quando a IA estiver indisponível ou com cota esgotada; o comportamento exato de degradação será validado com o parceiro (GSW).
- É obrigatório registrar/controlar o consumo de IA (chamadas e, quando disponível, tokens).
- RAG, embeddings, banco vetorial, múltiplos agentes e modelos próprios não são obrigatórios para o MVP.

## ⚠️ Fora do escopo (a validar com o parceiro)

- Ranking e competição entre usuários
- Grupos, comunidades e funcionalidades sociais avançadas
- Loja de recompensas / recompensas externas
- Múltiplos cases de validação completos no mesmo MVP
- Chat genérico (o mentor deve permanecer contextual à competência/atividade atual)

---

## 🗒️ Requisitos Não Funcionais

1. Manual de Instalação no Git
2. Manual do Usuário
3. Documentação da API e dos principais endpoints/integrações
4. Modelagem do banco de dados / estrutura de persistência
5. Chaves e segredos de APIs externas fora do código-fonte
6. Tratamento de indisponibilidade/esgotamento de cota da IA sem travar funcionalidades independentes dela
7. Registro e controle do consumo da IA (chamadas e tokens)

---

## 📌 Notas de Planejamento

> Última atualização: Sprint 0 (Planejamento) — Set/2026

- **Case de validação escolhido para a Sprint 1: Lógica de Programação** (variáveis, operadores, condicionais, loops, funções, listas, resolução de problemas).
- PLN é praticamente obrigatório: interpretação de perguntas, avaliação de respostas/desempenho, geração de feedback e/ou tradução de comandos em linguagem natural para chamadas de API.
- Decisão de arquitetura de IA em aberto: API externa vs. modelo local/leve vs. híbrido.
- Pontos a alinhar com o Fábio (parceiro GSW): funcionamento offline, nível de liberdade da solução, case de validação escolhido.
