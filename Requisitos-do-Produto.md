# Requisitos do Produto

| | |
| --- | --- |
| 🗓️ **Data prevista para entrega** | _a definir_ |
| 🟡 **Status do documento** | Rascunho inicial — Planejamento (Set/2026) |
| 🧩 **Case de validação (Sprint 1)** | **Lógica de Programação** |

## Links rápidos

| | |
| --- | --- |
| 🎨 **Designs** | _a definir_ |
| 🗃️ **Backlog** | [Backlog do Produto](Backlog-do-Produto) |
| 🏗️ **Arquitetura** | [Arquitetura do Sistema](Arquitetura-do-Sistema) |

---

## 🎯 Objetivo

Construir um **Coach Inteligente Gamificado** capaz de acompanhar o usuário desde a identificação do seu ponto de partida até a evolução dentro de uma habilidade escolhida, orientando-o, propondo atividades, acompanhando sua evolução e oferecendo feedback personalizado e engajador — utilizando PLN e IA de forma consciente, dado que o recurso de IA disponível pode ser gratuito ou ter limites de chamadas/tokens.

O núcleo do assistente deve poder ser adaptado para outras áreas sem necessidade de reconstrução completa da aplicação. **Case de validação escolhido para a Sprint 1: Lógica de Programação.**

## 🧩 Case de Validação — Lógica de Programação

Estrutura inicial da skill, conforme proposta da equipe:

```
Skill: Lógica de Programação
├── Variáveis
├── Operadores
├── Condicionais
├── Loops
├── Funções
├── Listas
└── Resolução de problemas
```

> Essa divisão em competências é o que permite acompanhar a evolução do usuário de forma granular (diagnóstico, progresso e jornada adaptativa por competência, não apenas por skill como um todo).

## 📊 Indicadores de sucesso

| **Meta** | **Detalhes** | **Indicador** |
| --- | --- | --- |
| Diagnosticar o nível inicial do usuário | Estimar domínio por competência antes de iniciar a jornada | Diagnóstico gerado com % de domínio por competência |
| Personalizar a jornada de aprendizagem | Caminho adaptado ao ponto de partida e ao desempenho do usuário | Jornada muda conforme desempenho (reforço, avanço, nova competência) |
| Prover feedback útil após atividades | Feedback indicando acerto, dificuldade e próximo passo | Feedback gerado por atividade, com apoio de IA/PLN |
| Engajar o usuário ao longo do tempo | Gamificação simples (XP, nível, streak, conquistas) | Métricas de uso recorrente (streak, retenção) |
| Usar IA de forma consciente | Funcionalidades essenciais continuam ativas mesmo sem IA disponível | Log de consumo de IA (chamadas/tokens) + comportamento de fallback testado |

## 🤔 Premissas

- Usuários: pessoas buscando desenvolver a competência de **Lógica de Programação** (case de validação da Sprint 1); o núcleo deve permanecer domain-agnostic para outros cases futuros.
- Regras determinísticas (XP, nível, progresso, conquistas) são executadas pela própria aplicação, não pela IA.
- A aplicação deve tratar indisponibilidade ou esgotamento de cota de IA sem impedir o uso de funcionalidades que não dependem dela — **comportamento exato ainda a validar com o parceiro (GSW)**.
- Estratégia de redução de consumo de IA a definir (contexto reduzido, memória resumida, cache de respostas, limite de saída ou reaproveitamento de conteúdo).
- RAG, embeddings, banco vetorial, múltiplos agentes e modelos próprios **não são obrigatórios** para o MVP.

## 🗒️ Requisitos Funcionais

> Cada épico abaixo terá sua própria página de PRD conforme for refinado. Ver [Backlog do Produto](Backlog-do-Produto) para a lista completa de épicos.

### 01 - Onboarding e Diagnóstico Inicial
Captura do objetivo do usuário (ex.: "quero aprender lógica de programação") e diagnóstico do nível de partida por competência.

→ *PRD a detalhar*

### 02 - Modelagem de Habilidades e Competências
Estrutura de dados para skills, competências e relações entre elas (skill tree), usando Lógica de Programação como case inicial.

→ *PRD a detalhar*

### 03 - Jornada Adaptativa
Definição e redefinição do caminho de aprendizagem com base no desempenho do usuário.

→ *PRD a detalhar*

### 04 - Atividades e Práticas
Apresentação de atividades por competência e nível de dificuldade (fácil, médio, difícil).

→ *PRD a detalhar*

### 05 - Avaliação de Atividades
Mecanismos de avaliação (ex.: testes automatizados para exercícios de código, correção objetiva).

→ *PRD a detalhar*

### 06 - Acompanhamento de Progresso
Cálculo e visualização do domínio por competência, separado da gamificação.

→ *PRD a detalhar*

### 07 - Feedback Personalizado (IA)
Geração de feedback pós-atividade usando PLN/IA.

→ *PRD a detalhar*

### 08 - Mentor Contextual (IA)
Interações tipo dica, explicação, esclarecimento de erro, dentro do contexto da competência/atividade atual.

→ *PRD a detalhar*

### 09 - Gamificação e Engajamento
XP, níveis, streak, conquistas.

→ *PRD a detalhar*

### 10 - Resources de Apoio
Conteúdos de apoio (Markdown) vinculados a competências, usados quando há dificuldade.

→ *PRD a detalhar*

### 11 - Conclusão de Experiência e Histórico
Resumo de evolução (antes/depois), continuidade e histórico de skills concluídas.

→ *PRD a detalhar*

## 🗒️ Requisitos Não Funcionais

1. Manual de Instalação no Git *(obrigatório Fatec)*
2. Manual do Usuário *(obrigatório Fatec)*
3. Documentação da API e dos principais endpoints/integrações
4. Modelagem do banco de dados ou estrutura utilizada para persistência
5. Chaves e segredos de APIs externas não podem ficar armazenados no código-fonte
6. A aplicação deve tratar indisponibilidade ou esgotamento da cota da IA sem impedir o uso das funcionalidades que não dependem dela
7. O sistema deve registrar e controlar o consumo da IA, incluindo quantidade de chamadas e, quando disponibilizado pelo provedor, tokens utilizados

## ⚠️ Fora do escopo

- Ranking e competição entre usuários
- Grupos e comunidades
- Loja de recompensas / recompensas externas
- Múltiplos tipos complexos de mídia
- Chat genérico (o mentor deve permanecer focado no contexto atual)
- Múltiplos cases completos no MVP (apenas Lógica de Programação na Sprint 1)
- Funcionalidades sociais avançadas

## 🎨 Design

_a definir_

## 🗃️ Links de referência

_a definir_
