# Snake Beats

![Snake Beats: a cobrinha que monta a música enquanto você joga](img/capa.jpg)

**[▶ Jogar no navegador](https://viniciusscholtze.github.io/snake-beats/)**

Snake Beats é o clássico jogo da cobrinha com uma trilha eletrônica que você monta enquanto joga. Cada comida coletada dispara um beat no tempo da música e grava uma nota num sequenciador de 16 passos. Conforme a pontuação sobe, novas camadas entram na faixa: hi-hats, percussão, synth pad, clap, arpejo, melodia e efeitos.

O jogo inteiro fica num único arquivo HTML, sem bibliotecas nem arquivos de áudio. Os sons são sintetizados em tempo real com a Web Audio API.

## Como jogar

Acesse **https://viniciusscholtze.github.io/snake-beats/** e clique em **Jogar**. Não precisa baixar nada.

### Instalar como aplicativo

Instalado, o jogo ganha um ícone na tela inicial, abre em tela cheia e funciona sem internet.

- **Android (Chrome):** toque em "Instalar como app", no rodapé do menu do jogo, ou no menu ⋮ do Chrome > "Instalar app".
- **iPhone (Safari):** toque em Compartilhar > "Adicionar à Tela de Início".
- **Computador (Chrome ou Edge):** clique no ícone de instalar, na barra de endereço.

Ao abrir com internet, o aplicativo pega a versão mais nova do jogo. Sem internet, ele usa a última cópia guardada. As fontes ficam guardadas a partir da segunda visita; antes disso, ele usa as fontes do aparelho.

Para jogar offline, baixe o repositório e abra `index.html` no navegador.

O áudio só começa depois do clique em **Jogar**, porque os navegadores bloqueiam som automático.

| Ação | Teclado | Mouse ou toque |
|---|---|---|
| Mover | Setas ou WASD | Clicar ou tocar no lado para onde virar, deslizar no tabuleiro ou usar o direcional na tela |
| Pausar / continuar | P, Esc ou Espaço | Botão Pausar |
| Ligar / desligar música | M | Botão Música, no menu ou no Mixer |
| Iniciar / jogar de novo | Enter | Botão Jogar ou Jogar de novo |

Pegue as comidas, cresça e evite as paredes e o próprio corpo. A partida começa e volta da pausa com uma contagem 3-2-1 no ritmo da música, e durante ela já dá para escolher a direção de saída. O jogo pausa sozinho se você trocar de aba.

**Pontuação:** cada comida vale 10 pontos. Comidas pegas em menos de 4 segundos uma da outra formam um combo, que soma 2 pontos por comida seguida, até +20. O total é multiplicado pela dificuldade: Fácil ×1, Normal ×1,5 e Difícil ×2. A barra amarela no topo do tabuleiro mostra quanto tempo resta para manter o combo.

Cada dificuldade tem o próprio recorde. No fim da partida aparecem pontos, comidas, camadas, tempo, maior combo e quanto faltou para o recorde.

## Modificações

O botão **Modificações**, no menu, abre opções que mudam as regras. Elas começam desligadas, podem ser combinadas e ficam salvas no navegador. Cada combinação tem recordes separados, então nenhuma interfere no recorde do jogo normal.

- **Sem paredes:** a cobrinha sai por um lado e entra pelo outro. Só o próprio corpo derruba.
- **Comidas especiais:** a cada 3 a 5 comidas surge uma comida extra, que some depois de alguns segundos. O anel em volta dela mostra o tempo restante.

  | Comida | Efeito |
  |---|---|
  | Dourada (3x) | Vale 3 vezes os pontos e some mais rápido |
  | Azul (floco de neve) | Câmera lenta por 6 segundos, sem mudar a música |
  | Roxa (2x) | Pontos em dobro por 8 segundos |

  As barras na borda de baixo do tabuleiro mostram quanto falta para cada efeito acabar.
- **Bônus de ritmo:** um anel se fecha em volta da comida a cada batida e fica amarelo enquanto o bônus vale. Pegar a comida na batida vale 1,5 vez os pontos; em cheio, o dobro. Fora da batida, os pontos são os normais. O placar e a tela de fim mostram quantas foram na batida.
- **Obstáculos:** a cada 3 comidas surge um bloco, até ocupar 5% do mapa. O lugar pisca em vermelho por pelo menos 2,5 segundos antes, e bater no bloco acaba a partida. Os blocos nunca encostam uns nos outros nem na borda, então sempre há passagem.
- **Relaxar:** sem derrota, para só montar a música. A cobrinha atravessa o próprio corpo e as bordas, a velocidade não aumenta e ela para de crescer quando ocupa um quarto do mapa. Não tem recorde e não combina com Obstáculos nem com Contra o tempo (ligar um desliga o outro). Para sair, pause e volte ao menu.
- **Contra o tempo:** 2 minutos para fazer o máximo de pontos. Um relógio no canto do tabuleiro mostra o tempo que falta e fica vermelho nos últimos 10 segundos. Bater ainda acaba a partida antes da hora. Quando o tempo acaba, aparece "Tempo esgotado" e a pontuação vale para um recorde próprio.

## Recursos

- **Música sincronizada ao BPM.** Um agendador com antecedência coloca cada nota no relógio do áudio, não em timers do navegador. As coletas esperam a próxima colcheia (no beat ou no contratempo), e as camadas novas entram no início do compasso seguinte.
- **Controle imediato.** A cobrinha vira no instante do comando, pelo teclado, mouse ou toque, sem esperar chegar na próxima célula.
- **Faixa que evolui.** Começa com kick, baixo e as suas notas, e ganha camadas conforme as comidas:

  | Comidas | Camadas |
  |---|---|
  | 0 | Kick, baixo e suas notas |
  | 3 | Hi-hats e percussão |
  | 5 | Synth pad |
  | 10 | Clap, arpejo e variações rítmicas |
  | 20 | Melodia e efeitos (riser e impacto) |
  | 35 | Drive (rolos de caixa e hats dobrados) |

  Esses números podem ser mudados no menu, em "Progressão musical". Depois da última camada, o arpejo e o baixo continuam variando a cada 10 comidas, a música muda de tom e, de tempos em tempos, a bateria para por 4 compassos e volta com tudo. Qualquer camada ativa pode ser silenciada ou trazida de volta durante a partida, tocando no nome dela.
- **Escolha da música.** No menu, ao lado de "Música", escolha uma das cinco músicas ou deixe em **Aleatória**, o padrão, que sorteia uma por partida sem repetir a anterior. A escolha fica salva. O nome da música aparece ao começar e no painel da música.

  | Música | Estilo | Acordes |
  |---|---|---|
  | Neon | synthwave | Am–F–C–G / F–G–Em–Am |
  | Pôr do sol | lo-fi, com balanço | Gmaj7–F#m7–Em7–A7 / Bm7–G–D–A |
  | Turbo | house, baixo corrido | Em–C–D–B / Am–C–G–D |
  | Cristal | pop | C–G–Am–F / F–G–Em–Am |
  | Meia-noite | dark, meio tempo | Cm–Ab–Eb–Bb / Fm–Ab–Bb–G |

  Cada uma tem duas partes, A e B, que se alternam a cada 8 compassos, com melodias, baixo, bateria e timbres próprios.
- **Suas notas.** Cada comida toca uma nota suave do acorde atual, que nunca se choca com a melodia, e a grava no sequenciador. Ela se repete a cada compasso, e uma comida nova no mesmo tempo substitui a anterior (até 8 notas).
- **Dificuldades com mapa próprio:**

  | Dificuldade | Mapa | Passo inicial | Passo mínimo |
  |---|---|---|---|
  | Fácil | 16 × 16 | 200 ms | 130 ms |
  | Normal | 22 × 22 | 170 ms | 110 ms |
  | Difícil | 28 × 28 | 145 ms | 95 ms |

  O passo é o tempo entre um movimento e outro da cobrinha. Ele diminui 1 ms por comida até o mínimo. O seletor de velocidade multiplica esses valores: Lenta ×1,15, Normal ×1 e Rápida ×0,9.
- **Velocidade e BPM independentes.** O BPM (96 a 140) controla só a música. A opção de aceleração musical sobe o BPM em 2 a cada 10 comidas, até +16, sem mudar a velocidade da cobrinha.
- **Visual neon.** Movimento suave entre células, partículas nas coletas e grade que pulsa com o kick. O visualizador de áudio lê o som que está saindo de verdade.
- **Salvar a faixa.** O jogo grava o som de cada partida, com a música e as suas coletas, do começo até o fim da faixa (a pausa não entra). Na tela de fim, o botão "Salvar faixa" baixa o arquivo de áudio (WebM no Chrome e no Firefox, M4A no Safari) com o nome da música e os pontos. No celular, ele abre o menu de compartilhar, para mandar direto no WhatsApp ou guardar nos arquivos. Ao voltar ao menu no meio da partida, a gravação é descartada.
- **Vibração no celular.** Em celulares Android, o aparelho dá um toque curto a cada comida, um toque duplo nas comidas especiais e nas comidas pegas na batida, e uma vibração mais longa ao bater ou quando o tempo acaba. Dá para desligar em "Vibração", no menu, que só aparece em aparelhos que vibram. O iPhone não deixa sites vibrarem.
- **Temas.** Seis combinações de cores para a cobrinha, a comida e o tabuleiro: Neon (o padrão), Pôr do sol, Terminal, Gelo, Lava e Retrô (verde de videogame antigo). Escolha em "Tema", no menu. A escolha fica salva e não muda as regras nem o recorde.
- **Mixer.** Volume separado para música e efeitos, que muda sem reiniciar a faixa.
- **Persistência.** O recorde de cada dificuldade e as configurações ficam salvos no navegador (`localStorage`).
- **Responsivo.** Funciona no desktop e no celular, com direcional na tela em dispositivos de toque.

## Como funciona

### Relógio musical

O motor musical (`M`) roda um agendador a cada 25 ms que programa as notas dos próximos 120 ms no relógio do `AudioContext`. Cada passo é uma semicolcheia, com duração de `60 / BPM / 4` segundos. Como as notas são marcadas no relógio do áudio, a música mantém o tempo mesmo se a animação engasgar.

### Coletas no tempo

Quando a cobrinha come, a coleta entra numa fila. Cada coleta da fila vai para a próxima colcheia livre do grid, uma por colcheia, e toca exatamente uma vez. Se várias comidas forem pegas quase juntas, elas viram colcheias seguidas, sem descartar nenhuma.

### Movimento da cobrinha

A cobrinha anda em intervalos fixos (`G.moveMs`), e a animação só interpola a posição desenhada entre uma célula e outra. As curvas entram na hora: no começo do movimento ele é refeito na nova direção, e depois disso o próximo movimento é adiantado e dura um pouco mais, para a velocidade média não mudar. Só a segunda de duas curvas quase simultâneas espera um instante numa fila de até 2 curvas. Cada curva é comparada com a direção que estará valendo quando ela for aplicada, então meia-volta nunca é aceita.

### Pausa e reinício

A pausa congela o `AudioContext` inteiro. Ao continuar, a música volta no mesmo compasso, sem notas duplicadas, e a cobrinha espera a contagem 3-2-1. A contagem segue o relógio do áudio, então cada número cai em cima de uma batida. Cada partida cria seu próprio grupo de nós de áudio. Ao reiniciar, o grupo anterior faz um fade-out curto e é desconectado, e as filas e as notas gravadas são zeradas.

### Desenho

O fundo, a grade e o brilho da comida são desenhados uma vez em imagens prontas e reaproveitados a cada quadro. O brilho da cobrinha usa traços translúcidos em vez de sombras do Canvas, para o jogo ficar leve também em placas de vídeo integradas.

### Síntese

Todos os instrumentos são feitos com osciladores, ruído branco e filtros:

- **Kick:** seno com queda de frequência.
- **Baixo:** dente de serra com sub-grave e filtro ressonante.
- **Hats, clap e caixa:** ruído filtrado.
- **Pad:** pares de dentes de serra levemente desafinados.
- **Melodia:** dente de serra com onda quadrada e vibrato.
- **Arpejo:** plucks curtos.
- **Coletas e suas notas:** marimba suave (senoides na fundamental e na oitava), com eco em colcheias nas coletas.

O baixo, o pad e o arpejo "respiram" junto com o kick (sidechain). Há delay e reverb gerado no próprio código, e um compressor no final evita distorção.

## Configuração

Os valores principais ficam no topo do script em `index.html`:

- `DIFFS`: velocidade inicial, velocidade mínima, aceleração e multiplicador de pontos de cada dificuldade.
- `BOARDS`: tamanho do mapa de cada dificuldade.
- `SPEEDS`: multiplicadores do seletor de velocidade.
- `COMBO_MS`: tempo para pegar a próxima comida sem perder o combo.
- `LATE_TURN`, `EARLY_TURN`, `MAX_STRETCH` e `TURN_SMOOTH_MS`: resposta e suavidade das curvas.
- `MODS` e `SPECIALS`: lista de modificações e as comidas especiais, com cor, prazo e chance de cada uma.
- `SLOW_MS`, `SLOW_FACTOR`, `DOUBLE_MS` e `GOLD_MULT`: duração e força dos efeitos.
- `LAYERS`: camadas musicais, volumes e envios para delay e reverb.
- `THEMES`: os temas de cores, com fundo, grade, cobrinha, olhos, comida e brilho do tabuleiro.
- `SONGS`: as músicas, com acordes das partes A e B, melodias, padrões de bateria e baixo, timbres e as mudanças de tom. `MOTIFS` guarda os pedaços de melodia usados para montá-las.
- `PROG`, `MELODY` e `ARP_PATTERNS`: acordes, melodia e padrões de arpejo.
- `DEFAULTS`: configurações iniciais, incluindo o BPM e o número de comidas de cada camada.

As constantes `EAT_GRID` e `EAT_CONTOUR`, junto do motor musical, definem em que tempo as coletas tocam e a ordem das notas no combo.

## Arquivos

| Arquivo | Função |
|---|---|
| `index.html` | O jogo completo |
| `snake-beats.html` | Redireciona links antigos para `index.html` |
| `manifest.webmanifest` | Nome, cores e ícones do aplicativo instalado |
| `sw.js` | Guarda o jogo no aparelho para abrir sem internet |
| `img/` | Capa usada na prévia dos links e no README, e os ícones do aplicativo |
| `LICENSE` | Licença MIT do projeto |
| `.gitattributes` | Mantém o fim de linha igual em todos os sistemas |

O site é publicado pelo GitHub Pages a partir da branch `main`. Cada envio para ela atualiza o jogo em um ou dois minutos.

## Tecnologia

- HTML, CSS e JavaScript puro
- Canvas 2D para o tabuleiro e o visualizador
- Web Audio API para síntese, agendamento, sidechain, delay, reverb e análise de frequência
- Fontes do Google Fonts (Tilt Neon, Chakra Petch e JetBrains Mono), com alternativas do sistema se não carregarem

## Licença

Código aberto sob a [licença MIT](LICENSE). Você pode usar, copiar, modificar e distribuir o jogo, inclusive em projetos comerciais, desde que mantenha o aviso de copyright e o texto da licença. O código é fornecido como está, sem garantia.
