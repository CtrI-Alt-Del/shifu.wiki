# Arquitetura do Sistema — Shifu

> Status: **rascunho inicial**. As decisões abaixo marcadas como "em aberto" precisam ser fechadas antes ou durante a Sprint 1.

## Visão Geral

_a definir — diagrama de alto nível dos componentes (mobile/web, backend, IA, banco de dados) assim que a stack for decidida._

## Decisões de Arquitetura

| Decisão | Opções em avaliação | Status |
| --- | --- | --- |
| Provedor de IA | API externa / modelo local ou leve / híbrido | 🟡 Em aberto |
| Funcionamento offline | Apenas features dependentes de IA caem sem internet/tokens vs. escopo maior offline | 🟡 Em aberto — alinhar com o parceiro (GSW) |
| Estratégia de redução de consumo de IA | Contexto reduzido, memória resumida, cache de respostas, limite de saída, reaproveitamento de conteúdo | 🟡 Em aberto (pelo menos uma é obrigatória) |
| Persistência | _a definir_ | ⚪ A definir |
| Hospedagem/Infra | Compartilhado, cloud, VPS, colocation ou dedicado (conforme matriz de competências do semestre) | ⚪ A definir |
| Stack Front-end | _a definir_ | ⚪ A definir |
| Stack Back-end | _a definir_ | ⚪ A definir |

> Nota do professor orientador: se optarem por modelo local, atenção a **tamanho do modelo e consumo de memória**.

## Modelagem de Dados

_a definir — entidades previstas: Usuário, Skill, Competência, Diagnóstico, Jornada, Atividade, Avaliação/Evidência, Progresso, Gamificação (XP/Nível/Streak/Conquistas), Resource, Histórico._

## Controle de Consumo de IA

Requisito não funcional obrigatório: registrar e controlar o consumo da IA (quantidade de chamadas e, quando disponibilizado pelo provedor, tokens utilizados).

- [ ] Definir onde esse registro será armazenado
- [ ] Definir o que acontece quando a cota se esgota (fallback determinístico)
- [ ] Definir estratégia de redução de consumo adotada

## Segurança

- Chaves e segredos de APIs externas não podem ficar armazenados no código-fonte (usar variáveis de ambiente / secrets manager).

## Referências

- [Requisitos do Produto](Requisitos-do-Produto)
- [Backlog do Produto](Backlog-do-Produto)
