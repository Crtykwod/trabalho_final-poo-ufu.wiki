# Requisitos

## Histórias de usuário

O backlog teve **9 histórias**: 1 de preparação do projeto (SCRUM-5) e 8 de produto. Todas foram escritas pelo PO em 1º de novembro e todas foram entregues.

| História | Pontos | Sprint | Entregue? |
|---|:-:|:-:|:-:|
| **SCRUM-5** · Como equipe, quero preparar o projeto (repositório, tecnologias e backlog) para iniciar o desenvolvimento | 13 | 1 | ✅ |
| **SCRUM-10** · Como jogador, quero enfrentar um novo monstro, o Esqueleto, para ter mais variedade de inimigos na masmorra | 6 | 2 | ✅ |
| **SCRUM-14** · Como jogador, quero confirmar antes de sair para não fechar o jogo sem querer | 2 | 2 | ✅ |
| **SCRUM-11** · Como jogador, quero ganhar uma Poção de Cura Maior como loot para recuperar mais vida de uma só vez | 7 | 3 | ✅ |
| **SCRUM-12** · Como jogador, quero ganhar a Espada de Fogo como loot para causar mais dano | 4 | 3 | ✅ |
| **SCRUM-13** · Como jogador iniciante, quero um botão "Ajuda" na tela inicial para aprender as regras antes de jogar | 6 | 3 | ✅ |
| **SCRUM-15** · Como jogador, quero ordenar as crônicas passadas por número de rodadas para encontrar minhas vitórias mais rápidas | 4 | 4 | ✅ |
| **SCRUM-16** · Como jogador, quero ver o total de vitórias e derrotas na tela de crônicas passadas para acompanhar meu desempenho | 5 | 4 | ✅ |
| **SCRUM-17** · Como jogador, quero ver um resumo ao fim da batalha (rodadas e XP ganho) para avaliar meu desempenho | 7 | 4 | ✅ |
| **Total** | **54** | | **9 de 9** |

A lista das histórias no Jira:

![Histórias no Jira](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/jira-historias.png)

### Critérios de aceite

Cada história de produto tem critérios de aceite no Jira. Uma história só foi para "Concluído" quando todos os critérios foram conferidos no jogo rodando.

**SCRUM-10 · Esqueleto**
- É o 2º adversário: Goblin → Esqueleto → Golem → Dragão Ancestral.
- É mais forte que o Goblin e mais fraco que o Golem.
- Tem ataque próprio, narrado na Crônica com texto diferente dos outros monstros.
- Ao ser derrotado, dá XP e deixa o Arco de Osso (arma rara, +4 de dano).
- O jogo continua terminando só ao vencer o Dragão, que agora é a 4ª batalha.

**SCRUM-14 · Confirmação ao sair**
- "Sair" pergunta "Deseja mesmo sair?" com Sim e Não.
- "Sim" fecha o jogo; "Não" mantém a tela inicial como estava.
- O X da janela pede a mesma confirmação.

**SCRUM-11 · Poção de Cura Maior**
- Restaura até 50 de vida (a comum restaura 20).
- Aparece no inventário e pode ser usada em batalha e fora dela.
- Continua no inventário depois de salvar e carregar.

**SCRUM-12 · Espada de Fogo**
- É uma arma rara com bônus maior que o do Cajado Rúnico (+5). Ficou com +7.
- Qualquer herói pode equipá-la, e o dano dos ataques aumenta.
- Continua equipada depois de salvar e carregar.

**SCRUM-13 · Botão Ajuda**
- Fica na tela inicial, acima de "Sair".
- Explica o objetivo, os três heróis, as ações de batalha e o salvamento automático.
- Fechar a ajuda volta à tela inicial.

**SCRUM-15 · Ordenar crônicas por rodadas**
- Clicar no cabeçalho "Rodadas" ordena da menor para a maior; clicar de novo inverte.
- A ordem é numérica: 9 vem antes de 10.

**SCRUM-16 · Totais nas crônicas passadas**
- Abaixo da tabela aparece "Vitórias: X · Derrotas: Y · Fugas: Z".
- Os totais batem com as linhas da tabela e se atualizam toda vez que a tela abre.

**SCRUM-17 · Resumo no fim da batalha**
- Na vitória: monstro derrotado, número de rodadas, XP ganho e itens obtidos.
- Na derrota: quantas rodadas o grupo resistiu.
- Os números batem com o que aparece na Crônica.

### Como o backlog mudou durante o projeto

O backlog não ganhou nem perdeu histórias, mas três delas foram refinadas nas plannings:

- **SCRUM-11 (planning da Sprint 3).** Para o Esqueleto deixar o Arco de Osso *e* a poção, o monstro precisou poder entregar mais de um item. Até então ele entregava exatamente um. Essa mudança no modelo também serviu à SCRUM-12.
- **SCRUM-15.** A história original falava em "turnos", mas a tela chama a coluna de "Rodadas". O texto foi alinhado à tela.
- **SCRUM-17 (planning da Sprint 4).** Como o monstro já podia deixar vários itens, o resumo passou a listar *todos* os itens obtidos.

## Requisitos não funcionais

| # | Requisito | Como foi atendido | Entregue? |
|---|---|---|:-:|
| RNF1 | Aplicação desktop com interface gráfica e backend orientado a objetos | Java 17 + Swing; domínio modelado em 3 hierarquias de classes (personagens, itens, exceções) | ✅ |
| RNF2 | Rodar em qualquer máquina com JDK 17, sem instalar nada além dele | Nenhuma dependência externa; scripts `compilar` e `executar` para Linux/macOS (`.sh`) e Windows (`.bat`) | ✅ |
| RNF3 | Não perder o progresso do jogador | Salvamento automático ao fim de cada batalha e a cada mudança no inventário | ✅ |
| RNF4 | Dados legíveis e à prova de corrupção | Saves em texto `chave=valor`; um arquivo corrompido gera um aviso (`ArquivoCorrompidoException`) em vez de derrubar o jogo, e linhas ilegíveis do histórico são ignoradas | ✅ |
| RNF5 | Interface em português e consistente | Todos os textos em português; um tema visual único (`Tema`) para cores, fontes e botões | ✅ |
| RNF6 | Separação de responsabilidades | Camadas MVC: o modelo não conhece Swing nem arquivos; a GUI só fala com o controlador | ✅ |
| RNF7 | Demonstração reproduzível | `--demo` fixa a semente dos dados, então as rolagens são as mesmas em toda apresentação | ✅ |
| RNF8 | Interface responsiva | Turnos síncronos na thread do Swing, sem threads de jogo concorrentes | ✅ |
