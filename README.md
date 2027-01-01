![Fire Emblem: As Pedras Sagradas · Tradução PT-BR · Setor 16](docs/img/capa.png)

# Fire Emblem: As Pedras Sagradas (PT-BR)

Tradução de **Fire Emblem: The Sacred Stones** (*Seima no Kouseki*, Game Boy Advance,
Nintendo e Intelligent Systems, 2004), o oitavo da série, para o português do Brasil.
Feita do zero pelo **Setor 16**.

**[Baixar a versão mais recente (Releases)](../../releases/latest)**

> **Aviso:** O jogo ainda não foi zerado do começo ao fim com a tradução nem testado em um console de verdade. Qualquer bug, é só avisar: [abra uma issue](../../issues).

O pacote traz o patch em BPS, o `LEIAME.txt` com todas as instruções e alguns
prints. Nenhum arquivo do jogo é distribuído: você aplica o patch na sua própria
ROM americana.

## O que foi traduzido

- Todo o texto do jogo, mais de 3.100 mensagens: as rotas de Eirika e de Ephraim,
  conversas de apoio, finais, tutoriais, menus, itens, armas, classes, descrições,
  janelas de ajuda e mensagens de batalha.
- O texto foi escrito com o inglês e o japonês lado a lado. O inglês dá a forma e o
  humor da fala; o japonês confere fatos, relações e tratamentos.
- Uma revisão inteira só da voz dos personagens: Lute se acha a melhor e diz isso como
  fato, L'Arachel é teatral em tudo, Marisa quase não fala.
- Gráficos com texto redesenhados com as letras do próprio jogo: tela-título, lenda da
  abertura, menus, títulos de capítulo, nomes no mapa-múndi, demonstração de classes,
  faixas de turno, status, preparação, batalha, Arena Link e Fim de Jogo.
- As letras que faltavam na fonte (ã, õ, Ã, Õ) foram desenhadas.
- As classes têm forma feminina: Vanessa é Cavaleira Pégaso, Lute é Maga.

## O que muda no jogo

Só duas coisas: as lojas secretas dos capítulos 14 e 19. As versões americana e japonesa
vendem itens diferentes nelas, e aqui cada loja junta as duas listas. A do 19 tem todos os
17 itens. A do 14 tem 20, o máximo que o jogo mostra, e quatro armas da americana ficaram
de fora. Preços, fases e o resto do jogo são os da versão americana. As listas completas
estão na seção 5.7 do [LEIAME.txt](LEIAME.txt).

## O mesmo padrão em toda a série

Itens, armas, magias, classes e siglas seguem um glossário só, comum a todas as
traduções de Fire Emblem do Setor 16. Quem jogou uma se acha nas outras:

- [A Espada do Selo](https://github.com/setor16ptbr/fire-emblem-a-espada-do-selo-ptbr) (GBA)
- [A Espada Ardente](https://github.com/setor16ptbr/fire-emblem-a-espada-ardente-ptbr) (GBA)
- [Genealogia da Guerra Santa](https://github.com/setor16ptbr/fire-emblem-genealogia-da-guerra-santa-ptbr) (Super Famicom)
- [Nova Trácia](https://github.com/setor16ptbr/nova-tracia) (Super Famicom)
- [Dragão das Sombras](https://github.com/setor16ptbr/fire-emblem-dragao-das-sombras-ptbr) (DS)
- [Novo Mistério do Emblema](https://github.com/setor16ptbr/fire-emblem-novo-misterio-do-emblema-ptbr) (DS)

O que existe no Fire Emblem Heroes, o único jogo da série com tradução oficial em
português do Brasil, segue o nome dele. As decisões de tradução estão na seção 5 do
[LEIAME.txt](LEIAME.txt).

## Prints

| | | |
|:---:|:---:|:---:|
| ![Tela-título](docs/img/prints/01-titulo.png)<br>Tela-título | ![Diálogo](docs/img/prints/03-dialogo.png)<br>Diálogo | ![Batalha](docs/img/prints/06-batalha.png)<br>Batalha |
| ![Lenda da abertura](docs/img/prints/02-abertura.png)<br>Lenda da abertura | ![Previsão de combate](docs/img/prints/05-previsao.png)<br>Previsão de combate | ![Dados da unidade](docs/img/prints/08-status.png)<br>Dados da unidade |
| ![Faixa de turno](docs/img/prints/07-turno.png)<br>Faixa de turno | ![Título de capítulo](docs/img/prints/10-capitulo.png)<br>Título de capítulo | ![Demonstração de classes](docs/img/prints/12-classe.png)<br>Demonstração de classes |

Os 13 prints estão em [docs/img/prints](docs/img/prints).

## Como aplicar

Você precisa da ROM americana **Fire Emblem: The Sacred Stones (USA, Australia)**, sem
nenhum patch:

| | CRC32 | SHA-1 |
|---|---|---|
| Original (`.gba`, 16.777.216 bytes) | `A47246AE` | `c25b145e37456171ada4b0d440bf88a19f4d509f` |
| Traduzida v0.9.3 (33.554.432 bytes) | `1F15E69D` | `96441503af2363423b0a2c21a082610b704d9186` |

Aplique o `.bps` com o [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
(no navegador) ou o Flips. As ROMs europeia, japonesa e do Virtual Console **não**
servem. O passo a passo está no LEIAME.

## Uso de inteligência artificial

A tradução foi feita com ajuda de IA, sob direção e revisão humana:

- **Claude (Anthropic):** tradução a partir do inglês e do japonês, revisão de voz,
  ferramentas, montagem do patch, testes em emulador e gráficos montados com as letras
  originais do jogo.
- **Gemini:** só as letras de "Novo nível!", feitas para A Espada Ardente e
  reaproveitadas aqui.
- **Direção e revisão humana (Epion, Setor 16):** decisões de nomes, tom e vozes, e
  aprovação das falas reescritas.

## Créditos

- **Epion (Setor 16):** tradução, direção do projeto e revisão.
- **[fireemblem8u](https://github.com/FireEmblemUniverse/fireemblem8u)** e
  **[fireemblem8j](https://github.com/curiosity-led-me-here/fireemblem8j):**
  descompilações usadas como referência técnica. O patch não usa código delas.

A tradução foi feita do zero: nenhum texto, fonte ou gráfico de traduções anteriores
foi usado.

O conteúdo próprio deste repositório está sob a [licença MIT](LICENSE).
Fire Emblem e todo o conteúdo do jogo pertencem aos seus donos (Nintendo e
Intelligent Systems). Esta é uma tradução de fã, sem fins lucrativos e sem
relação com eles.

---

### English

Brazilian Portuguese translation of *Fire Emblem: The Sacred Stones* (Game Boy
Advance) by Setor 16, released as *As Pedras Sagradas*. Translated from scratch with the
American and Japanese scripts side by side; the in-game graphics were redrawn in
Portuguese, and item, class and weapon names match our other Fire Emblem translations.
One gameplay change: the secret shops in chapters 14 and 19 combine the American and
Japanese item lists.
Download the BPS patch from [Releases](../../releases/latest) and apply it to the clean
American ROM *Fire Emblem: The Sacred Stones (USA, Australia)* (CRC32 `A47246AE`). Made
with AI assistance (Claude and Gemini) under human direction and review. The game has not been beaten from start to finish with the patch yet, nor tested on real hardware.
No game data is included.
