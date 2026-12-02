# GDD — Looppip

> **Guia Oficial do Jogo para Toda a Equipe** · **Estúdio:** Petal Twirl Studio · **Versão Atual:** `0.4.0-alpha.3`
> Escrito em linguagem direta e visual para **Marketing, Arte, Áudio, Game Design e Programação**. *(Detalhes técnicos de código ficam isolados na última seção).*

---

## Por onde começar? (Guia por Área)

| Sua área na equipe | O que ler primeiro |
| :--- | :--- |
| **Marketing** | [1. O Jogo & Marketing](#1-o-jogo--marketing) · [4. Os 4 Mundos](#4-os-4-mundos--fases) |
| **Game Design** | [2. Como o Jogo Funciona](#2-como-o-jogo-funciona-e-o-clone-temporal) · [3. Looppip, Poderes e Jardim](#3-looppip-movimentos-proteção-e-jardim) · [4. Os 4 Mundos](#4-os-4-mundos--fases) · [5. Itens, Inimigos e Mini-Games](#5-colecionáveis-inimigos-e-mini-games) |
| **Pixel Art** | [6. Direção de Arte & Pixel Art](#6-direção-de-arte--pixel-art) · [4. Os 4 Mundos](#4-os-4-mundos--fases) |
| **Sound Design** | [7. Áudio e Música](#7-áudio-e-música) · [4. Os 4 Mundos](#4-os-4-mundos--fases) |
| **Programação** | [8. Guia Técnico (Exclusivo Dev)](#8-guia-técnico-exclusivo-para-programação) |

---

## 1. O Jogo & Marketing

### Em uma frase
**Looppip** é um jogo de plataforma 2D em pixel art onde uma pequena criatura da natureza volta no tempo usando um **Clone** que repete seus passos de 3 segundos atrás — misturando ação, quebra-cabeças e resgate de abelhas em mundos ameaçados pela ação humana e tecnológica.

![Cenário real de Looppip na floresta](gdd-assets/sc_W01L01A01.png)
*Print real do jogo: Looppip com sua ampulheta na floresta do Mundo 01, próximo a uma abelha.*

### Ficha Rápida
| Item | Detalhe |
| :--- | :--- |
| **Nome do Jogo** | **Looppip** *(nome de projeto: Time's Seed)* |
| **Estilo** | Plataforma 2D de ação e quebra-cabeças em pixel art vibrante |
| **Onde vai rodar** | **PC (Steam — AppID `3254910`)** e **Navegador (WebGL / Spawndd)** |
| **Idiomas prontos (Demo)** | Português (BR), Inglês, Espanhol, Chinês Simplificado e Chinês Tradicional *(futuros: Alemão, Japonês e Russo)* |
| **Jogadores** | 1 jogador (campanha por mundos + mini-games + jardim de colheita) |
| **Público-alvo** | Jogadores que gostam de plataforma 2D charmosa, desafios criativos e estética pixel art (classificação livre) |

### O que faz Looppip se destacar? (Pontos-chave para Marketing)
1. **Você joga com o seu próprio passado:** O Clone Temporal não é apenas um efeito visual — ele é uma ferramenta viva que você congela, reposiciona e usa como ponto de teleporte.
2. **Mensagem ecológica e atual sem ser pesada:** A jornada passa por incêndios florestais, poluição dos mares, industrialização descontrolada e o avanço da Inteligência Artificial.
3. **Acolhedor, mas cheio de segredos:** Escudos de cogumelo, abelhas fofas, sementes que viram plantas no jardim, mini-games e skins colecionáveis.

### Jornada do Jogador (Fluxo da Demo e da Campanha)

```mermaid
flowchart LR
    A["Tela Inicial<br/>(Idioma + Aviso)"] --> B["Tutorial<br/>(3 áreas guiadas)"]
    B --> C["Mundo 1: Lar em Chamas<br/>(Demo vai até aqui)"]
    C --> D["Tela de Agradecimento<br/>(Vitrine de Skins + Wishlist)"]
    C -. "Jogo Completo" .-> E["Mundo 2:<br/>Praia e Mar Poluídos"]
    E -.-> F["Mundo 3:<br/>Floresta Industrial"]
    F -.-> G["Mundo 4:<br/>Era da IA"]
```

---

## 2. Como o Jogo Funciona e o Clone Temporal

### Como funciona uma fase (Passo a Passo)
Cada **Mundo** tem **3 Leveis**, e cada **Level** é dividido em **3 áreas (fases)** conectadas — sendo a última área do Level 03 sempre a luta contra o **Chefe (Boss)** daquele mundo.

Em cada área comum, o objetivo principal é simples de entender logo nos primeiros segundos: **explorar o cenário, resgatar as 3 colmeias de abelhas e atravessar a porta de saída que se abre automaticamente**. Além disso, cada área conta com **3 chaves do Mini-Game 01** e **algumas flores especiais (moedas de skin)** escondidas pelo caminho.

```mermaid
flowchart TD
    Start(["Entra na Área"]) --> Explore["Explora usando Pulos,<br/>Ações e Clone Temporal"]
    Explore --> Bees{"Resgatou todas as<br/>3 Colmeias?"}
    Bees -- "Não" --> Alert["Seta na borda avisa se<br/>alguma colmeia ficou para trás"]
    Alert --> Explore
    Bees -- "Sim" --> Door["Porta de saída abre!"]
    Door --> Next(["Avança para a próxima área"])

    Explore -. "Opcional" .-> Keys["3 Chaves do Mini-Game 01"]
    Keys -.-> Portal["Abre Portal do Mini-Game 01<br/>(volta ao mesmo lugar)"]
    Explore -. "Opcional" .-> Flowers["Flores Especiais<br/>(Moedas de Skin)"]
    Explore -. "Opcional" .-> Seed["Resgata Semente NPC"]
    Seed -.-> Garden["Planta no Jardim (Harvest)"]
```

### A Mecânica Principal: Clone Temporal e Volta no Tempo
Um **Clone translúcido** acompanha Looppip o tempo todo, repetindo exatamente onde ele esteve **3 segundos atrás**.

![Demonstração 1: Usando o Rewind para atravessar um bloco de puzzle](gdd-assets/rewind-puzzle-anim.svg)
*Exemplo 1 (Puzzle): congelando o Clone do outro lado, Looppip aciona o botão e atravessa o bloco fechado com o Rewind.*

![Demonstração 2: Usando o Rewind para se proteger da queda nos espinhos](gdd-assets/rewind-espinhos-anim.svg)
*Exemplo 2 (Proteção): ao errar um salto e cair rumo aos espinhos, o Rewind puxa Looppip de volta em segurança para onde o Clone estava.*

- **Voltar no Tempo (Rewind):** O mundo inteiro congela por um instante e Looppip é puxado de volta para a posição do Clone com um efeito de distorção na tela. Depois de usar, leva **3 segundos** para recarregar.
- **Congelar Clone (Stop Clone):** Trava o Clone parado no lugar — perfeito para deixar um "ponto seguro" antes de arriscar um salto ou apertar um botão difícil.
- **Chamar Clone (Reclone):** Puxa o Clone imediatamente para onde Looppip está e reinicia a contagem de 3 segundos.
- **Zonas Seguras:** Em trechos mais difíceis, se Looppip tomar dano dentro de uma zona segura, o jogo puxa ele de volta automaticamente (mesmo sem recarga pronta), evitando frustração.

### Controles (Teclado e Controle)
> **Importante para toda a equipe:** O jogo foi pensado para **teclado e controle (Xbox, PlayStation e Switch)** — o mouse fica desligado nos menus. Todos os botões exibem automaticamente o ícone certo do controle que o jogador estiver usando.

| O que faz | Teclado | Controle (Xbox / PS / Switch) |
| :--- | :--- | :--- |
| **Andar e Nadar** | Setas `←` `→` `↓` `↑` | Analógico esquerdo ou D-Pad |
| **Pular / Pulo Duplo** | `↑` | `A` / `✕` / `B` |
| **Correr** | `Shift` | `RT` / `R2` |
| **Botão de Ação** *(falar, pegar, arremessar, plantar, chutar, pisão, ataque)* | `X` | `X` / `□` / `Y` |
| **Voltar no Tempo (Rewind)** | `Z` | `Y` / `△` / `X` |
| **Chamar Clone** | `A` | `LB` / `L1` |
| **Congelar / Soltar Clone** | `S` | `RB` / `R1` |
| **Pausar** | `Esc` | `Start` |

---

## 3. Looppip: Movimentos, Proteção e Jardim

### Movimentos Principais
Looppip responde de forma rápida e intuitiva: soltar o botão de pulo cedo faz um pulo baixinho; segurar faz um pulo alto. Ele também tem uma pequena folga ao sair da beirada de plataformas para o pulo nunca parecer "injusto".

![Animação dos movimentos principais de Looppip](gdd-assets/movimentacao-anim.svg)

- **Pulo e Pulo Duplo:** Um salto principal + um segundo salto no ar.
- **Pisão (Stomp):** Apertar `↓` + Ação no ar faz Looppip mergulhar com força. Serve para **quebrar blocos no chão**, **sacudir árvores para derrubar prêmios**, **pular mais alto em cogumelos-trampolim** e **tirar todas as moedas de um cogumelo de uma vez**.
- **Chute Lateral (SideKick):** Apertar Ação enquanto corre dá um impulso rápido para frente que **quebra paredes rachadas**. *(Com a Pena de Vento, funciona também no ar!).*
- **Natação:** Dentro d'água, Looppip nada livremente em todas as direções e dá um salto forte para fora ao alcançar a superfície.
- **Pegar, Mirar e Arremessar:** Objetos leves (como bombas d'água e sementes) podem ser carregados e arremessados. Itens pesados deixam Looppip mais lento, mas sementes não pesam.

### Vida e Escudos em Camadas
Looppip tem **4 folhas de vida** no canto superior esquerdo da tela. Antes de perder vida, cogumelos usados como chapéu e o poder ativo protegem o jogador nesta ordem:

![Ordem de proteção de escudos e vida de Looppip](gdd-assets/escudos-camadas.svg)

```mermaid
flowchart LR
    Hit(["Looppip sofre um golpe"]) --> Pit{"Caiu em um<br/>abismo?"}
    Pit -- "Sim" --> Dead["Perde tudo e volta<br/>ao último Checkpoint"]
    Pit -- "Não" --> Mush{"Está usando<br/>Cogumelo?"}
    Mush -- "Sim" --> Downgrade["Cogumelo absorve o golpe<br/>(Master → Mega → Super → Normal)"]
    Mush -- "Não" --> Feather{"Está com a<br/>Pena de Vento?"}
    Feather -- "Sim" --> LosePower["Perde a Pena<br/>(vida continua intacta)"]
    Feather -- "Não" --> HP["Perde 1 Folha de Vida"]
    HP --> Check{"Sobrou vida?"}
    Check -- "Sim" --> Inv["Pisca invencível por 1,35s"]
    Check -- "Não" --> Dead
```

### Poderes e Skins
- **Pena de Vento (Poder do Mundo 01):** Muda o visual de Looppip, libera rajadas de vento à distância, permite Chute Lateral no ar, protege o Pisão contra fogo e funciona como um escudo extra.
- **Poderes dos Mundos 02, 03 e 04:** `[A definir]`
- **Skins:** Looppip pode vestir diferentes visuais (mostrados na vitrine ao final da Demo), desbloqueados com as **Flores Especiais (moedas de skin)** coletadas nas áreas. A folhinha na cabeça aparece sempre que ele não estiver usando chapéu de cogumelo.

### O Jardim de Sementes (Sistema de Colheita)
Durante as fases, o jogador encontra **Sementes amigáveis** passeando pelo cenário. Ao conversar e resgatá-las, elas vão para o Jardim, onde podem ser plantadas para gerar recompensas recorrentes:

```mermaid
flowchart LR
    S1["1. Encontra Semente<br/>na fase"] --> S2["2. Leva ao Jardim<br/>e planta na terra fértil"]
    S2 --> S3["3. Vence fases<br/>normais"]
    S3 --> S4["4. Planta cresce<br/>e evolui sozinha"]
    S4 --> S5["5. Gera recompensa<br/>para novas fases"]
```

| Semente | Quantas fases para evoluir | O que ela dá de recompensa |
| :--- | :---: | :--- |
| **Beet** | 1 fase | Chuva de **50 moedas** |
| **Stella** | 1 fase | **1 Pena de Vento** |
| **Purploom** | 2 fases | **1 Mega Cogumelo** (escudo forte) |
| **Onny** | 2 fases | **Vida extra** *(em ajuste)* |
| **Semente 5** | 3 fases | `[A definir]` |

---

## 4. Os 4 Mundos & Fases

A campanha acompanha Looppip por **4 mundos**, cada um representando uma ameaça diferente ao equilíbrio da natureza — evoluindo de incêndios na floresta até o avanço extremo da Inteligência Artificial.

![Jornada visual pelos 4 mundos de Looppip](gdd-assets/mundos-jornada.svg)

### Estrutura Padrão de Mundos, Leveis e Áreas
Todo mundo da campanha segue a mesma organização para manter ritmo, progressão clara e recompensas consistentes:

```mermaid
flowchart LR
    W(["1 Mundo<br/>(3 Leveis · 9 Áreas)"]) --> L1["Level 01<br/>3 Áreas"]
    L1 --> L2["Level 02<br/>3 Áreas"]
    L2 --> L3["Level 03<br/>2 Áreas + Área 03: Boss"]
```

- **3 Leveis por Mundo:** Cada mundo possui exatamente **3 Leveis** (totalizando 9 áreas).
- **3 Áreas (fases) por Level:** Cada Level é dividido em **3 áreas** sequenciais.
- **Chefe no encerramento:** A **última área do Level 03 (Área 03)** é sempre reservada para a **luta contra o Boss** daquele mundo.
- **Conteúdo padrão de cada área:** **3 colmeias** (obrigatórias para abrir a saída), **3 chaves do Mini-Game 01** e **algumas flores especiais (moedas de skin)**.

---

### Mundo 01 — Lar em Chamas *(Em Produção / Presente na Demo)*
- **Ambientação:** Floresta vibrante e cavernas subterrâneas ameaçadas por incêndios.
- **Tema Principal:** Incêndios florestais e proteção da natureza.
- **Inimigos:** Criaturas de fogo (patrulheiros e atiradores de bolas de fogo) e o chefe **Fire God**.
- **Mecânicas de Destaque:** Plantas que cospem bombas d'água para apagar incêndios e derrotar inimigos, botões coloridos, portões temporizados e enchentes que liberam áreas de natação.
- **Leveis e Áreas:**
  - **Tutorial:** 3 áreas curtas ensinando pulo, Clone, Rewind (com câmera lenta se o jogador cair!) e resgate de abelhas.
  - **Level 01 (3 áreas):** 2 áreas de floresta + 1 área de caverna.
  - **Level 02 (3 áreas):** 2 áreas de caverna + 1 Área Bônus (que encerra a Demo).
  - **Level 03 (3 áreas):** 2 áreas `[A definir]` + **Área 03: Luta contra o Boss (Fire God)**.

![Arte da tela inicial mostrando a floresta em chamas](gdd-assets/main-screen_bg2.png)
*Arte da tela inicial retratando o contraste entre a floresta viva e as chamas ao fundo.*

---

### Mundo 02 — Praia e Mar Poluídos *(Planejado)*
- **Ambientação:** Ambiente aquático — praias, costa e fundo do mar.
- **Tema Principal:** **Poluição dos mares e do ar.**
- **Inimigos:** **Slimes de lodo** formados pela sujeira acumulada no oceano.
- **Poder Elementar / Upgrade:** `[A definir]`
- **Leveis e Áreas:** 3 Leveis × 3 áreas *(Área 03 do Level 03 = Luta contra o Boss)* — `[Detalhes: A definir]`
- **Chefe do Mundo 02:** `[A definir]`
- **Mecânicas Exclusivas & Puzzles:** `[A definir]`
- **Trilha Sonora & Ambiência:** `[A definir]`

---

### Mundo 03 — Floresta Industrializada *(Planejado)*
- **Ambientação:** Uma área industrializada da floresta — já **sem árvores ou com pouquíssimas árvores** restantes, tomada por fábricas, metal e estruturas industriais.
- **Tema Principal:** **Desmatamento e industrialização descontrolada.**
- **Inimigos:** **Monstros feitos de mecanismos e maquinários**, inspirados em ferramentas industriais (serras, prensas, engrenagens, etc.).
- **Poder Elementar / Upgrade:** `[A definir]`
- **Leveis e Áreas:** 3 Leveis × 3 áreas *(Área 03 do Level 03 = Luta contra o Boss)* — `[Detalhes: A definir]`
- **Chefe do Mundo 03:** `[A definir]`
- **Mecânicas Exclusivas & Puzzles:** `[A definir]`
- **Trilha Sonora & Ambiência:** `[A definir]`

---

### Mundo 04 — Avanço da Inteligência Artificial *(Planejado)*
- **Ambientação:** Ambiente dominado pela tecnologia avançada e sistemas de IA. `[Detalhes visuais: A definir]`
- **Tema Principal:** **O avanço da Inteligência Artificial.**
- **Inimigos:** **IAs sofisticadas que copiam o comportamento do jogador** e executam **movimentos complexos** (testando tudo que o jogador aprendeu sobre movimentação e Clone Temporal).
- **Poder Elementar / Upgrade:** `[A definir]`
- **Leveis e Áreas:** 3 Leveis × 3 áreas *(Área 03 do Level 03 = Luta contra o Boss)* — `[Detalhes: A definir]`
- **Chefe do Mundo 04:** `[A definir]`
- **Mecânicas Exclusivas & Puzzles:** `[A definir]`
- **Trilha Sonora & Ambiência:** `[A definir]`

---

### Peças de Quebra-Cabeça Disponíveis para Criar Fases
| Peça de Cenário | O que faz na prática |
| :--- | :--- |
| **Blocos Rachados** | Chão quebra com **Pisão**; parede quebra com **Chute Lateral** |
| **Plataformas Frágeis** | Tremem por 1 segundo e caem depois que Looppip pisa — reaparecem em seguida |
| **Plataformas Móveis** | Andam de um lado para o outro (algumas só começam a andar quando você pisa) |
| **Cogumelo-Trampolim** | Joga Looppip para longe; dar **Pisão** nele aumenta ainda mais o impulso |
| **Botões Coloridos (Vermelho/Azul/Verde)** | Ligam ou desligam blocos da mesma cor na fase |
| **Botão Cinza Temporizado** | Abre ou fecha passagens por poucos segundos (mostra contagem regressiva) — ideal para combinar com o Clone! |
| **Planta d'Água + Fogo** | Chutar a planta gera uma bomba d'água que apaga chamas e derrota inimigos de fogo |
| **Paredes Secretas & Árvores** | Paredes ficam transparentes ao encostar; dar Pisão perto de árvores derruba prêmios escondidos |

---

## 5. Colecionáveis, Inimigos e Mini-Games

### Itens para Coletar nas Fases
- **Colmeias (3 por área):** Objetivo principal. Ao tocar, 5 abelhas voam até o contador da tela; resgatar todas abre a porta de saída.
- **Chaves do Mini-Game 01 (3 por área):** Juntar as 3 abre um portal especial para o Mini-Game 01 (Roleta das 8 Caixas).
- **Flores Especiais / Flores Roxas (algumas por área — Moedas de Skin):** Itens secretos escondidos pelo cenário usados como **moedas para desbloquear skins** — emitem um som suave quando aparecem na tela para dar uma dica ao jogador.
- **Moedas Comuns:** Coletadas pelo caminho, de inimigos derrotados e de cogumelos.
- **Cogumelos de Cenário:** Escolha divertida! Pular em cima ou dar Pisão solta várias moedas; apertar Ação ao lado transforma o cogumelo em **chapéu-escudo**.

### Inimigos por Mundo
| Mundo | Inimigo | Como age | Como derrotar |
| :---: | :--- | :--- | :--- |
| **01** | **Fire Zin** | Anda de um lado para o outro na plataforma. **Pular na cabeça machuca Looppip!** | Vento ou Água |
| **01** | **Flame Zon** | Fica parado e atira bolas de fogo quando Looppip chega perto (o fogo fica no chão). | Vento ou Água |
| **01** | **Fire God** *(Chefe)* | Tranca a arena, patrulha, lança bolas de fogo e invoca chuva de meteoros. | 5 acertos de Água |
| **02** | **Slimes de Lodo** | Criaturas viscosas feitas da sujeira do oceano. `[Padrões: A definir]` | `[A definir]` |
| **03** | **Monstros Mecânicos** | Feitos de maquinários e ferramentas industriais. `[Padrões: A definir]` | `[A definir]` |
| **04** | **IAs Avançadas** | Copiam o comportamento do jogador e fazem movimentos complexos. `[Padrões: A definir]` | `[A definir]` |

### Mini-Games
1. **Roleta das 8 Caixas (Ativo na Demo):** Entra pelo portal das 3 Chaves. O Clone corre em círculo passando por 8 caixas em **3 rodadas** (cada vez mais rápido). Você aperta **Voltar no Tempo** na hora certa para abrir a caixa escolhida e ganhar combos de moedas, Cogumelos ou Pena de Vento. Ao terminar, volta exatamente para onde estava na fase!
2. **Sobrevivência 360º (Protótipo):** 60 segundos girando uma arma d'água no centro da tela contra ondas de inimigos, usando o Rewind para empurrá-los para trás e estourando bolhas de prêmios.

---

## 6. Direção de Arte & Pixel Art

![Print real do jogo mostrando a interface na tela](gdd-assets/sc_W01L02A01.png)
*Print real mostrando a leitura limpa da interface: rosto e 4 folhas de vida à esquerda, moedas e colmeias (0/3) à direita.*

### Regras Visuais Essenciais para a Equipe de Arte
- **Estética:** Pixel art limpa, vibrante e legível, com forte contraste entre o personagem (dourado/verde), os cenários e os perigos (fogo laranja, lodo tóxico, metal frio, neon de IA).
- **Resolução base:** Toda a arte é pensada em **`640×360` pixels**, que escala de forma nítida (sem borrar) para `1280×720` (2×) e `1920×1080` (3×).
- **Profundidade (Parallax):** Os cenários usam várias camadas de fundo que se movem em velocidades diferentes para dar sensação de profundidade.
- **Interface (HUD):** Minimalista e intuitiva — rosto de Looppip, 4 folhas de vida, ícone do chapéu/pena à esquerda; moedas e colmeias (`0/3`) à direita; popups rápidos só quando pega Chaves ou Flores Roxas.
- **Skins de Looppip:** Todas as skins compartilham exatamente o mesmo número e ordem de quadros de animação da roupa padrão. **Sempre manter a mesma estrutura de frames** ao criar novas skins!
- **Efeito Visual do Tempo:** O Rewind usa uma onda circular de distorção na tela + partículas próprias para aparecer, pausar e reposicionar o Clone.
- **Textos em Chinês:** O jogo usa fontes pixeladas para idiomas latinos e troca automaticamente para fonte legível sem serifa quando o jogador escolhe Chinês.

---

## 7. Áudio e Música

### Direção Sonora
- **Música contínua:** Quando o jogador passa de uma área para outra dentro do mesmo ambiente (por exemplo, da área 1 para a área 2 da floresta), a música **continua tocando sem cortar**.
- **Filtros de ambiente:** Ao mergulhar na água, o som ganha automaticamente efeito subaquático abafado; cavernas têm ambiência própria.
- **Dicas sonoras para gameplay:** Colmeias deixadas para trás disparam alerta discreto; Flores Roxas escondidas tocam um som contínuo suave enquanto estão visíveis na tela.

### Mapa de Trilhas Musicais
| Momento do Jogo | Situação |
| :--- | :--- |
| Tela Inicial, Tutorial, Floresta, Caverna, Bônus, Mini-Game, Hub, Chefe 01 e Créditos | ✅ **Trilhas já integradas** |
| **Mundo 02** *(Praia, Mar e Poluição)* | `[A definir]` |
| **Mundo 03** *(Floresta Industrializada)* | `[A definir]` |
| **Mundo 04** *(Avanço da IA)* | `[A definir]` |

### Principais Grupos de Efeitos Sonoros (40 sons já integrados)
- **Looppip:** Pulo, Pulo Duplo, Aterrissagem, Pisão, Chute, Pegar/Arremessar, Dano, Morte e todos os sons do Clone/Rewind.
- **Poderes e Coleta:** Cogumelo, Pena, ataques de Vento, Moedas, Chaves, Flor Roxa, Alerta de Colmeia e Fim de Fase.
- **Cenário e Inimigos:** Checkpoint, parede quebrando, água, cogumelo-trampolim, falas e bolas de fogo.

---

## 8. Guia Técnico *(Exclusivo para Programação)*

> Esta seção concentra os detalhes de engine e código para o time de desenvolvimento, mantendo o restante do GDD limpo para as demais áreas.

- **Engine e Pacotes:** Unity **`6000.3.25f1`** (Unity 6.3 LTS) · URP 2D `17.3.0` · Input System `1.20.0` · Cinemachine `2.10.7` · DOTween · FMOD Studio · Localization `1.5.8` · Steamworks.NET (`AppID 3254910`) · Unity Analytics `6.3.0`.
- **Regras Unity 6.3:** Usar sempre `rbody.linearVelocity` e `rbody.bodyType` (nunca `.velocity` ou `.isKinematic`). `PixelPerfectCamera` vem de `UnityEngine.Rendering.Universal`. Scripts em `Assets/Scripts/` ficam no namespace global, salvos em **UTF-8**.
- **Pausa do Tempo:** O Rewind **não altera `Time.timeScale`**; entidades verificam `PlayerController.Instance.timeIsPaused` (ou usam `PauseWhenTimePauses` / `SaveVariables`).
- **Sorting Layers (ordem de renderização):** `Default` → `Trees` → `TileBackground` → `Background` → `Itens` → **`Player`** → `Water` → **`Tilemap`** → `Enemy` → `Particles` → `Front objects` → `Ground` → `Walls` → `Decor` → `AbovePlayer` → **`UI`** → **`CameraSortingLayer`** *(textura capturada até `UI` para o `RewindDistortionShader`)*.
- **Save System:** JSON em `Application.persistentDataPath/save_slot0..3.json` (single-slot ativo em `Title`/`ThankYou`). Salva na entrada da área (após 1 frame) e ao concluir um Level.
- **Restrições WebGL (Spawndd):** Proteger `Gamepad.SetMotorSpeeds` com `#if UNITY_WEBGL && !UNITY_EDITOR`; aguardar `FMODUnity.RuntimeManager.HaveAllBanksLoaded`; botão Exit no Pause deve retornar à cena `Title`.
- **Analytics (LGPD/GDPR):** Gerido exclusivamente via `EndUserConsent` (não chamar `StartDataCollection`/`StopDataCollection`).
- **Pendências Técnicas Conhecidas:**
  - Resolver conflito de bindings (`S` em `Restart`/`StopClone` e `RB` em `StopClone`/`ForceRestart`).
  - Persistir `HarvestSystem` e `specialCoinIDList` no `SaveData`.
  - Proteger/remover cheats de feira (BGS) antes do lançamento.
- **Git:** Criar branches `feature/<nome>` ou `fix/<nome>` a partir de `dev`; nunca commitar direto na `main`; usar `UnityYAMLMerge` para `.unity` e `.prefab`.
