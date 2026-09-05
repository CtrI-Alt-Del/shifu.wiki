# Critérios de Aceitação Gerais

> ⚠️ Um item só pode entrar em Sprint se **todos os critérios aplicáveis ao seu tipo** estiverem satisfeitos. O PO é responsável por validar o DoR antes do Planning.

Esta página consolida a **Definition of Ready (DoR)** e a **Definition of Done (DoD)** do projeto Shifu. Estrutura inspirada no processo usado pela equipe no semestre anterior (Animus), adaptada ao contexto do Coach Inteligente Gamificado.

---

## ✅ Definition of Ready (DoR)

### 📖 Story (História de Usuário)

- [ ] A história está escrita no formato: *Como \<usuário\>, quero \<funcionalidade\> para \<motivação\>*, usando a terminologia do domínio do case ativo (ex.: skill, competência, diagnóstico, jornada, atividade, progresso)
- [ ] O campo **Requisito** está preenchido com a URL do RF correspondente em [Requisitos do Produto](Requisitos-do-Produto)
- [ ] A história está vinculada ao Épico correto no Jira
- [ ] As **regras de negócio** estão descritas na description, incluindo comportamento esperado da IA quando aplicável
- [ ] Os **dados envolvidos** estão definidos: campos, tipos, validações e origem (input do usuário, banco interno ou gerado pela IA)
- [ ] Os **critérios de aceitação** estão listados no formato: *Dado que... Quando... Então...*
- [ ] Protótipo/wireframe aprovado pelo PO, ou referenciado no campo Requisito
- [ ] Estimativa de esforço atribuída pelo time (Planning Poker)
- [ ] Tasks técnicas criadas, vinculadas e estimadas individualmente em horas
- [ ] Sem dependências externas não resolvidas

### ⚙️ Task (Técnica)

- [ ] Campo **Requisito** preenchido com a URL do RF/RNF correspondente
- [ ] Vinculada à Story pai no Jira
- [ ] **Objetivo técnico** descrito: o que implementar e em qual camada (front-end, back-end, IA/PLN, banco de dados, infra)
- [ ] **Critérios de conclusão técnica** definidos
- [ ] Estimativa não ultrapassa 4 horas (senão, dividir antes de entrar em Sprint)
- [ ] Responsável atribuído

### 💡 Tarefa Lógica

- [ ] Objetivo da tarefa descrito (ex.: reunião com parceiro, entrega de design, documentação)
- [ ] Entregável esperado definido: o que será produzido e onde será registrado
- [ ] Campo Requisito preenchido quando aplicável
- [ ] Responsável atribuído

### 🐛 Bug

- [ ] Comportamento incorreto descrito objetivamente
- [ ] Passos para reprodução listados
- [ ] Comportamento esperado descrito
- [ ] Ambiente informado
- [ ] Prioridade avaliada pelo PO ou Tech Lead
- [ ] Vinculado à Story/Task de origem, quando identificável

---

## 📝 Templates de description por tipo de issue

### Story

```
## 🎯 Critérios de Aceitação
- Dado que... Quando... Então...

## 📋 Regras de Negócio
-

## 📊 Dados Envolvidos
| Campo | Tipo | Origem | Validação |
|-------|------|--------|-----------|
|       |      |        |           |

## 🔗 Dependências
-

## ✅ DoR Checklist
- [ ] Critérios de aceitação definidos
- [ ] Protótipo aprovado
- [ ] Tasks criadas e vinculadas
- [ ] Estimativa atribuída
```

### Task (técnica)

```
## 🎯 Objetivo Técnico
Descreva o que deve ser implementado e em qual camada.

## ✔️ Critério de Conclusão
A task está concluída quando:
-

## ⚠️ Observações / Dependências
-

## ✅ DoR Checklist
- [ ] Vinculada à Story pai
- [ ] Estimativa ≤ 4h
- [ ] Responsável atribuído
```

### Bug

```
## 🐛 Comportamento Incorreto
Descreva o que está acontecendo.

## 🔁 Passos para Reprodução
1.
2.
3.

## ✅ Comportamento Esperado
Descreva o que deveria acontecer.

## 📱 Ambiente
- Dispositivo/Plataforma:
- Build/Versão:
```

---

## ✅ Definition of Done (DoD)

> _a definir com o time — sugestão de itens a começar:_

- [ ] Código revisado (code review aprovado por outro membro)
- [ ] Testes relevantes escritos e passando
- [ ] Critérios de aceitação da Story validados
- [ ] Sem segredos/chaves hardcoded no código
- [ ] Documentação (README/wiki) atualizada quando aplicável
- [ ] Deploy/merge feito conforme o pipeline definido
