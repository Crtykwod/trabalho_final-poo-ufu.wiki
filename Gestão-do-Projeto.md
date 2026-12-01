# Gestão do Projeto

## Metodologia

Usamos **Scrum**, com as adaptações do cronograma da disciplina: 4 sprints de cerca de uma semana, cada uma com planning e review entregues em vídeo de até 3 minutos. A gestão ficou toda no **Jira**, no projeto *Grupo 5* (chave `SCRUM`), e o código, no GitHub.

**Como cada sprint funcionou:**

1. **Planning.** O grupo escolhia as histórias da sprint no backlog e quebrava cada uma em tarefas (subtasks). Cada tarefa recebia pontos. A partir de 23/11, a pedido da professora, toda tarefa passou a ter também tempo estimado, na convenção **1 ponto = 1 hora**, e a história passou a ter a soma dos pontos das suas tarefas.
2. **Execução.** As tarefas andavam no scrum board (*A fazer → Em andamento → Concluído*). No código, cada história ganhava um branch próprio (`feature/SCRUM-NN-...`), que voltava para a `main` com um merge `--no-ff`. Assim o histórico do git mostra uma entrega por história.
3. **Review.** O sistema rodando era demonstrado e conferido com os critérios de aceite de cada história. Nas Sprints 3 e 4, cada critério virou uma verificação automática (`assert`) no roteiro que grava o vídeo da review: se o jogo não fizesse o que o critério pede, a gravação falhava.

**Definição de pronto.** Uma história só ia para "Concluído" quando:
- todos os critérios de aceite foram conferidos no jogo rodando;
- o código estava na `main`;
- todas as tarefas dela estavam concluídas.

## Papéis

| Integrante | Papel | Responsabilidades |
|---|---|---|
| **Victor Valle** | Product Owner | Escreveu o backlog (as 9 histórias, em 01/11) e cadastrou as tarefas das Sprints 1 a 3. |
| **Carlos Samuel** | Desenvolvedor e Scrum Master | Implementou as histórias (responsável por todos os cards das Sprints 2 a 4), conduziu as cerimônias, gravou os vídeos e manteve o Jira atualizado. |
| **João Lucas** | Tech lead | Responsável pelas decisões técnicas: a stack (Java 17 + Swing, sem dependências externas), a arquitetura em camadas e o fluxo de git (um branch por história, merge `--no-ff`). Apoio técnico às estimativas nas plannings. |

## Números do projeto

| Métrica | Valor |
|---|---|
| Kick-off (workshop de requisitos) | 26/10/2026 |
| Backlog escrito no Jira | 01/11/2026 |
| Sprints | 4 |
| Histórias | 9 (1 de preparação + 8 de produto), **9 entregues** |
| Tarefas (subtasks) | 32, todas concluídas |
| Pontos estimados | 54 pontos, o mesmo que 54 horas estimadas |
| Commits na `main` durante o PDS | 19, sendo 9 merges de branches de história |

### Sprints

| Sprint | Planejada | Real no Jira | Histórias | Tarefas | Pontos |
|---|---|---|:-:|:-:|:-:|
| 1 | 28/10 – 02/11 | 01/11 15h46 → fechada em 02/11 | SCRUM-5 | 4 | 13 |
| 2 | 04/11 – 11/11 | 04/11 → tarefas prontas em 10/11 → fechada em 14/11 | SCRUM-10, 14 | 6 | 8 |
| 3 | 14/11 – 22/11 | 14/11 → tarefas prontas em 23/11 → fechada em 24/11 | SCRUM-11, 12, 13 | 11 | 17 |
| 4 | 25/11 – 29/11 | iniciada em 30/11 23h02 → fechada em 30/11 23h17 | SCRUM-15, 16, 17 | 11 | 16 |

### Cerimônias

| Data | Cerimônia | Entregável |
|---|---|---|
| 26/10 | Workshop de requisitos (kick-off) | Usuários no Jira; alinhamento com a cliente (professora) |
| 02/11 | Fim da Sprint 1 | Vídeo: backlog, board e status da Sprint 1 |
| 03/11 | Planning da Sprint 2 | Vídeo: backlog, histórias e tarefas estimadas |
| 12/11 | Review da Sprint 2 | Vídeo: board, status e sistema funcionando |
| 13/11 | Planning da Sprint 3 | Vídeo: backlog, histórias e tarefas estimadas |
| 23/11 | Review da Sprint 3 | Vídeo: board, status e sistema funcionando |
| 24/11 | Planning da Sprint 4 | Vídeo: backlog, histórias e tarefas estimadas |
| 30/11 | Review da Sprint 4 | Vídeo: board, status e sistema funcionando |
| 02/12 | Entrega final e seminário | Este relatório + código no GitHub |

### Scrum board

Os boards das Sprints 3 e 4 na review, com as três histórias de cada uma em "Concluído":

![Board da Sprint 3](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/jira-board-sprint3.png)

![Board da Sprint 4](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/jira-board-sprint4.png)

### Burndown

O relatório de burndown do Jira mede os **story points das histórias**, e só os pontos que estavam na sprint **no momento em que ela começou**. Nas Sprints 1 e 2, os pontos estavam só nas tarefas. Na Sprint 3, os pontos das histórias entraram depois do início. Por isso o Jira desenha um burndown vazio para essas três sprints. Isso foi um aprendizado do projeto; ver a seção de transbordos abaixo.

Para ter o burndown de todas as sprints, reconstruímos o gráfico com os dados do próprio Jira: os pontos de cada tarefa, abatidos no dia em que ela foi concluída.

![Burndown reconstruído](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/burndowns.png)

O burndown da Sprint 4 direto do Jira, a única com os pontos nas histórias desde o início:

![Burndown da Sprint 4 no Jira](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/jira-burndown-sprint4.png)

### Velocidade

![Relatório de velocidade do Jira](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/jira-velocidade.png)

O gráfico do Jira mostra 0 nas Sprints 1 e 2, compromisso 0 com 17 entregues na Sprint 3 e 16 de 16 na Sprint 4. A diferença tem a mesma causa do burndown. Pelos pontos das tarefas, a velocidade real foi **13, 8, 17 e 16 pontos**: média de 13,5 pontos por sprint.

## Transbordos

**Escopo: nenhum transbordo.** Nenhuma história ou tarefa passou de uma sprint para a seguinte. Tudo o que entrou em cada sprint foi concluído nela.

**Calendário: houve atrasos, e eles estão registrados no Jira com as datas reais.**

- **Sprint 2.** As tarefas ficaram prontas em 10/11, dentro do prazo, mas a sprint só foi fechada no Jira em 14/11, três dias depois do fim.
- **Sprint 3.** As tarefas foram concluídas em 23/11, **um dia depois** do fim planejado (22/11). A sprint foi fechada em 24/11, o dia da planning seguinte.
- **Sprint 4.** Foi o maior atraso. Planejada para 25 a 29/11, ela não foi iniciada no Jira nesse período. Começou só em 30/11, às 23h02, e as três histórias foram implementadas, testadas e concluídas na mesma noite. Preferimos registrar as datas reais a retroagir o início para 25/11. O burndown da Sprint 4 mostra isso: os 16 pontos caem de uma vez.

**Estimativas.** Nas duas primeiras sprints, os pontos ficaram só nas tarefas, e o Jira não soma tarefas na história. Em 23/11, na review da Sprint 3 e a pedido da professora, todas as tarefas, inclusive as das sprints anteriores, passaram a ter pontos **e** tempo estimado, e cada história passou a ter a soma das suas tarefas. A Sprint 4 foi a primeira planejada assim desde o início.

## Backlog inicial e backlog final

**Backlog inicial (01/11).** As 9 histórias da tabela de [[Requisitos]], todas criadas pelo PO no mesmo dia. A coluna "Created" da lista do Jira mostra isso:

![Histórias no Jira](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/jira-historias.png)

**Backlog final (30/11).** As mesmas 9 histórias, todas em "Concluído", e o backlog do produto vazio.

**O que foi planejado foi executado?** Em escopo, sim: as 9 histórias planejadas foram entregues, sem histórias cortadas nem novas. Três delas foram refinadas nas plannings (ver [[Requisitos]]). Em prazo, não totalmente: a Sprint 3 terminou um dia depois, e a Sprint 4 foi comprimida num único dia.
