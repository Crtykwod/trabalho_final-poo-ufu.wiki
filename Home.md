![A Crônica da Masmorra](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/logo.png)

# A Crônica da Masmorra

**Trabalho final de Processo de Desenvolvimento de Software (PDS) · Grupo 5**<br>
Profa. Fabíola S. F. Pereira · Bacharelado em Sistemas de Informação

| Integrante | Papel |
|---|---|
| Victor Valle | Product Owner |
| Carlos Samuel | Desenvolvedor e Scrum Master |
| João Lucas | Tech lead |

Código: [github.com/Crtykwod/trabalho_final-poo-ufu](https://github.com/Crtykwod/trabalho_final-poo-ufu) · Gestão: Jira, projeto **Grupo 5** (chave `SCRUM`)

---

## O que é o sistema

A Crônica da Masmorra é um RPG por turnos para desktop, escrito em Java 17 com interface Swing.

O jogador monta um grupo de três heróis (um Guerreiro, um Mago e um Arqueiro) e desce uma masmorra enfrentando, em ordem, o Goblin, o Esqueleto, o Golem e o chefe, o Dragão Ancestral. A cada vitória, o grupo ganha experiência e itens. Esses itens vão para um inventário compartilhado: armas para equipar e poções para usar dentro ou fora da batalha.

Toda batalha é narrada na **Crônica**, um registro em texto que mostra o que cada herói fez. O progresso é salvo automaticamente em arquivos de texto, então dá para fechar o jogo e continuar depois. A tela **Crônicas passadas** guarda o histórico de todas as batalhas.

## Por que escolhemos este software

Partimos de um jogo que já existia: o projeto final de Programação Orientada a Objetos, que tinha backend orientado a objetos e interface gráfica, como o trabalho exige. A escolha teve dois motivos.

1. **O foco do trabalho é o processo.** Com uma base funcionando, cada sprint podia entregar algo visível ao jogador em vez de gastar semanas em infraestrutura. Isso deixou o tempo livre para praticar o que a disciplina cobra: backlog, planning, estimativas, board e review.
2. **Jogo combina bem com histórias de usuário.** "Como jogador, quero…" tem um usuário óbvio, e cada história é fácil de demonstrar na review. Um monstro novo, um item novo ou uma tela nova aparecem na hora.

Na prática, o produto do PDS é a evolução desse jogo: 8 histórias de produto, entregues em 4 sprints.

## Telas do sistema

**Tela inicial.** O botão **Ajuda** entrou na Sprint 3.

![Tela inicial](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/tela-inicial.png)

**Batalha.** A Crônica mostra o mesmo comando "Atacar" virando golpe de espada, bola de fogo e tiro crítico.

![Batalha](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/tela-batalha.png)

**Resumo da vitória** (Sprint 4): monstro, rodadas, XP ganho e itens obtidos.

![Resumo da vitória](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/tela-vitoria-resumo.png)

**Crônicas passadas** (Sprint 4): totais abaixo da tabela, e a coluna Rodadas ordenável.

![Crônicas passadas](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/tela-cronicas-ordenada.png)

Mais telas: [criação do grupo](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/tela-criacao.png) · [inventário](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/tela-inventario.png) · [ajuda](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/tela-ajuda.png) · [resumo da derrota](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/tela-derrota-resumo.png)

## Como executar

Requer o JDK 17 ou mais novo.

```bash
./scripts/executar.sh          # Linux/macOS
scripts\executar.bat           # Windows
```

## Páginas deste relatório

1. [[Requisitos]]
2. [[Gestão do Projeto|Gestão-do-Projeto]]
3. [[Análise e Projeto|Análise-e-Projeto]]
4. [[Conclusão]]
