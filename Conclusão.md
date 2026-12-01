# Conclusão

As 9 histórias planejadas foram entregues em 4 sprints. A Crônica da Masmorra saiu do PDS com:

- um monstro novo (o Esqueleto);
- dois itens novos (Poção de Cura Maior e Espada de Fogo), com monstros que podem deixar mais de um item;
- confirmação ao sair e uma tela de ajuda;
- as Crônicas passadas ordenáveis e com totais;
- um resumo ao fim de cada batalha.

## Lições aprendidas

### Processo

- **Estimar no nível que a ferramenta mede.** Nas Sprints 1 e 2, os pontos estavam só nas tarefas, e o Jira mede velocidade e burndown pelos pontos das histórias. O resultado foram gráficos zerados. A lição: decidir na primeira planning *onde* os pontos vão, e conferir um relatório do Jira logo na primeira semana, não no fim.
- **Começar a sprint no dia certo é parte do trabalho.** A Sprint 4 ficou parada de 25 a 29/11 e foi feita inteira na noite da review. Funcionou porque as histórias eram pequenas e bem especificadas, mas o burndown em penhasco mostra o risco. Bastaria uma história ser maior para o atraso virar transbordo de escopo.
- **Registrar a verdade no Jira.** Preferimos iniciar a Sprint 4 com a data real a retroagir para 25/11. O histórico honesto vale mais do que um gráfico bonito: é a partir dele que se discute o que melhorar.
- **Refinar histórias na planning.** As três histórias refinadas (SCRUM-11, 15 e 17) mostram que o backlog escrito no dia 01/11 não precisava estar perfeito. A planning é o momento de ajustar a história ao que o produto já é.

### Desenvolvimento

- **Critério de aceite testável.** Escrever o critério com números ("restaura até 50 de vida", "9 vem antes de 10", "os números batem com a Crônica") permitiu transformar cada critério numa verificação automática. Nas Sprints 3 e 4, o vídeo da review só era gravado se todos os critérios passassem.
- **Um branch por história.** Com merges `--no-ff`, cada entrega aparece separada no histórico do git e pode ser revertida sozinha. Ficou fácil apontar no código "isto é a SCRUM-16".
- **Arquitetura em camadas se paga na manutenção.** As histórias do PDS mexeram em poucos arquivos cada, porque regra, tela e persistência já estavam separadas desde o projeto de POO.
- **Testar a tela, não só a regra.** O resumo da SCRUM-17 estava certo, mas a Crônica *na tela* não mostrava os itens guardados antes do diálogo aparecer. A regra passava nos testes; só o teste pela interface pegou a diferença.

## Dificuldades encontradas

- **Aprender o Jira durante o projeto.** Configurar estimativas de tempo nas subtarefas, entender por que os gráficos saíam vazios e operar sprints exigiu pesquisa. Algumas operações, como iniciar e fechar sprints, foram feitas pela API do Jira.
- **Gestão do tempo.** A Sprint 3 terminou um dia depois do planejado, e a Sprint 4 não começou na data prevista e acabou comprimida num único dia. Manter o ritmo de uma sprint por semana foi mais difícil do que planejar as histórias.
- **Vídeos de até 3 minutos.** Mostrar board, status das tarefas e o sistema funcionando em 3 minutos exigiu roteiro. As reviews passaram a ser narradas e gravadas a partir de um roteiro fixo.
- **Evoluir código existente sem quebrar o que funcionava.** Mudanças como o loot com vários itens afetaram o modelo, o serviço, a tela e o save. Cada uma precisou ser conferida no jogo inteiro, não só na parte nova.
