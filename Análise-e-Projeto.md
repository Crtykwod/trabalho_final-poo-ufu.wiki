# Análise e Projeto do Software

## Projeto arquitetural

O sistema é uma aplicação **desktop monolítica** em Java 17, organizada em **camadas no estilo MVC**. Não tem servidor nem banco de dados: roda inteiro numa JVM, e os dados ficam em arquivos de texto ao lado do jogo.

| Camada | Pacote | Responsabilidade | Não pode |
|---|---|---|---|
| Interface gráfica (View) | `rpg.gui` | Telas Swing trocadas por `CardLayout`, diálogos e componentes pintados à mão | Ter regra de negócio dentro de listener |
| Controlador | `rpg.controlador` | Fachada única entre as telas e os serviços; guarda o estado da sessão (grupo ativo, batalha corrente) | Importar Swing |
| Serviços | `rpg.servico` | Regras: andamento da batalha, criação e salvamento do grupo, sequência de monstros | Conhecer Swing ou arquivos |
| Modelo | `rpg.modelo.*` | Entidades do domínio: personagens, itens, inventário, batalha e Crônica | Conhecer Swing ou fazer I/O |
| Persistência | `rpg.persistencia` | Saves em texto `chave=valor` e histórico de batalhas | Ser chamada pela GUI diretamente |
| Exceções | `rpg.excecao` | Hierarquia própria, com base em `JogoException` | — |

O fluxo de uma ação é sempre o mesmo. A tela chama o controlador, o controlador chama um serviço, e o serviço altera o modelo e narra o que aconteceu na Crônica. Erros de regra sobem como `JogoException` até a tela, que mostra a mensagem num diálogo.

### Diagrama de componentes e implantação

![Diagrama de componentes](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/diagrama-componentes.png)

**Implantação.** Um único executável roda na JVM do computador do jogador. Os scripts `compilar` e `executar` (`.sh` e `.bat`) compilam e rodam o jogo sem Maven nem bibliotecas externas. A pasta `dados/` é criada na primeira execução.

## Projeto de componentes

### Diagrama de pacotes

![Diagrama de pacotes](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/diagrama-pacotes.png)

| Componente | Principais classes |
|---|---|
| `rpg.app` | `Principal`: monta as dependências e abre a janela. `--demo` fixa a semente dos dados. |
| `rpg.gui` | `JanelaPrincipal`, `TelaInicial`, `TelaCriacaoDeGrupo`, `TelaDeBatalha`, `TelaDeInventario`, `TelaDeHistorico`, `Dialogos`, `Tema` |
| `rpg.controlador` | `ControladorDeJogo` |
| `rpg.servico` | `ServicoDeBatalha`, `ServicoDeGrupos`, `GeradorDeMonstros` |
| `rpg.modelo.personagem` | `Personagem` (abstrata) → `Heroi` (abstrata) → `Guerreiro`, `Mago`, `Arqueiro`; `Monstro` (abstrata) → `Goblin`, `Esqueleto`, `Golem`, `DragaoAncestral`; `GrupoDeHerois` |
| `rpg.modelo.item` | `Item` (abstrata) → `Arma`, `PocaoDeCura`, `PocaoDeMana`; interface `Usavel`; `Inventario` |
| `rpg.modelo.combate` | `Batalha`, `Cronica`, `LinhaDaCronica` e os enums de ação, estado e evento |
| `rpg.persistencia` | interface `RepositorioDeGrupos` → `RepositorioDeGruposEmArquivoTexto`; `HistoricoDeBatalhas` |
| `rpg.excecao` | `JogoException` → `NomeDeHeroiInvalidoException`, `ManaInsuficienteException`, `InventarioCheioException`, `PersistenciaException` → `ArquivoCorrompidoException` |

### Diagrama de classes

![Diagrama de classes](https://raw.githubusercontent.com/wiki/Crtykwod/trabalho_final-poo-ufu/imagens/diagrama-classes.png)

O diagrama foi atualizado a cada sprint, junto com o código. Por exemplo, ele mostra o `Monstro` com uma **lista** de itens de recompensa (Sprint 3) e a `Batalha` com o `lootColetado` (Sprint 4). As fontes `.mmd` ficam em [`docs/uml`](https://github.com/Crtykwod/trabalho_final-poo-ufu/tree/main/docs/uml).

## Propriedades de projeto

**Polimorfismo no centro da regra de batalha.** O serviço de batalha não sabe qual herói está agindo. Ele só chama `atacar()`:

```java
// ServicoDeBatalha.executarAcaoDoHeroi
case ATACAR ->
    batalha.getCronica().adicionar(heroi.atacar(batalha.getMonstro()), TipoDeEvento.ATAQUE);
```

Cada subclasse responde do seu jeito. É por isso que a mesma rodada narra um golpe de espada, uma bola de fogo e um tiro crítico:

```java
// Mago
public String atacar(Personagem alvo) {
    if (mana >= 3) {
        mana -= 3;
        int dano = danoBase() + 6 + Sorte.rolar(6);
        alvo.receberDano(dano);
        return getNome() + " conjura uma Bola de Fogo em " + alvo.getNome() + " — " + dano + " de dano!";
    }
    ...
```

**Uma única fonte de verdade.** Antes da SCRUM-10, a sequência de monstros ficava no `GeradorDeMonstros`, e o fim de jogo era uma constante separada (`3`) no controlador. Acrescentar o Esqueleto faria o jogo terminar no Golem. A correção deixou a lista como a única fonte, e o fim de jogo passou a ser derivado dela:

```java
// GeradorDeMonstros
public int totalDeBatalhas() {
    return SEQUENCIA.size();
}

// ControladorDeJogo
public boolean venceuOJogo() {
    return grupoAtivo != null && grupoAtivo.getBatalhasVencidas() >= geradorDeMonstros.totalDeBatalhas();
}
```

**Baixo acoplamento com a persistência.** Os serviços dependem da interface, não do formato do arquivo. Trocar o texto por um banco mudaria só uma classe:

```java
public interface RepositorioDeGrupos {
    void salvar(GrupoDeHerois grupo) throws PersistenciaException;
    GrupoDeHerois carregar(String nome) throws PersistenciaException;
    List<String> listarNomes() throws PersistenciaException;
    boolean existe(String nome) throws PersistenciaException;
    void excluir(String nome) throws PersistenciaException;
}
```

**Mudanças pequenas e localizadas por história.** Como cada camada tem uma só responsabilidade, as histórias mexeram em poucos arquivos.

- **SCRUM-11 (Sprint 3).** O loot virou uma fila na `Batalha`. As telas continuaram pegando "o próximo item", agora até a fila esvaziar.

  ```java
  private final Deque<Item> lootPendente = new ArrayDeque<>();
  ```

- **SCRUM-15 (Sprint 4).** Para a ordenação numérica, bastou declarar o tipo da coluna. O ordenador do próprio Swing faz o resto.

  ```java
  // TelaDeHistorico: Rodadas como número — o ordenador compara 9 antes de 10
  public Class<?> getColumnClass(int coluna) {
      return coluna == COLUNA_RODADAS ? Integer.class : String.class;
  }
  ```

**Exceção não é controle de fluxo.** Situações esperadas viram mensagem; só o que é realmente excepcional vira exceção.

- Uma poção de mana usada em quem não tem mana devolve "sem efeito".
- A Cura Arcana sem mana **lança** `ManaInsuficienteException`, e o turno do herói é preservado.
- Um save corrompido lança `ArquivoCorrompidoException`, que a tela mostra sem derrubar o jogo.

## Sketches

O visual foi definido antes do código em [`docs/design-visual.md`](https://github.com/Crtykwod/trabalho_final-poo-ufu/blob/main/docs/design-visual.md). O documento define a paleta (breu, pedra, tocha, pergaminho), a tipografia e os esboços das telas, com a Crônica como peça central da batalha. As telas novas do PDS (Ajuda, totais e resumos) reaproveitaram essa direção: os mesmos diálogos e o mesmo `Tema`.
