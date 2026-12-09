# Kart Lap Timer: cronômetro de kart GPS 100% embarcado, com guia 3D e central no navegador

> **Projeto privado.** Este repositório existe para documentar a arquitetura, a matemática, os números medidos e hospedar o guia visual 3D e a central do aparelho. **Não contém o código-fonte do firmware embarcado.** Tudo o que está aqui foi executado e medido no PC (Windows 10, CPython 3.13, Chrome headless) no estado `20e1ea6` do repositório privado, em dezembro de 2026. **Nada rodou ainda num ESP32 físico**; o que não foi provado está na seção 6.

![MicroPython](https://img.shields.io/badge/MicroPython-2B2728?style=for-the-badge&logo=micropython&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-149ECA?style=for-the-badge&logo=react&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![WebGL2](https://img.shields.io/badge/WebGL2-990000?style=for-the-badge&logo=webgl&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

### [Abrir o guia 3D e a central ao vivo →](https://gabriel-nux.github.io/kart-lap-timer-showcase/)

![Guia 3D: a câmera percorre os cinco atos da montagem e um clique no fio TX2 abre o guia de solda](assets/demo-3d-guia.gif)

*Guia 3D no navegador: a câmera percorre os cinco atos da montagem e um clique real no fio TX2 → RX abre o passo a passo da solda. Gravado no Chrome headless (renderização por software), a partir do build publicado.*

**Gabriel Berlofa** · Engenharia de Software · sistemas embarcados, Python, TypeScript

**Neste documento:** [Resumo](#resumo-em-uma-tela) · [Telas](#telas) · [1 Problema](#1-o-problema-e-as-restrições-físicas) · [2 Arquitetura](#2-arquitetura-de-software-e-disciplina-de-engenharia) · [3 Matemática](#3-matemática-da-cronometragem-e-dot-art-de-1-bit) · [4 Guia 3D e central](#4-guia-visual-3d-e-central-100-no-navegador) · [5 Resultados](#5-resultados-medidos) · [6 Não provado](#6-o-que-ainda-não-está-provado)

---

## Resumo em uma tela

| Pergunta | Decisão | Evidência (medida no PC) |
|---|---|---|
| Como cronometrar sem torre, transponder nem celular? | GPS u-blox NEO-M8N a **10 Hz** (`UBX-NAV-PVT`) num ESP32; a volta é o cruzamento de um segmento A→B, calculado no próprio aparelho | erro de **interpolação** ≤ 3 ms em 12 ângulos de circuito, sem ruído |
| Como não perder centímetros no `float32` do ESP32? | posição em **inteiros de 10⁻⁷ grau**, subtração da origem em inteiro e só depois escala | graus absolutos em `float32` erram até **0,38 m**; com float de 30 bits, **1,67 m**; o caminho inteiro fica abaixo de 1 cm |
| E se a pista não estiver cadastrada? | **Auto-Linha**: reta a mais de 35 km/h por 1,5 s cria a linha; a 1ª volta válida a grava no `tracks.json` com troca atômica | 146 de 146 mutações mortas, inclusive "boot ignora o `.bak` de uma troca interrompida" |
| Como provar que o código de placa roda no MicroPython, sem placa? | núcleo puro verificado por **AST**: sem `typing`, sem `__future__`, anotações só em string | teste que varre a árvore sintática de todo o firmware e se autotesta com exemplos proibidos |
| Os testes pegam defeito de verdade? | mutação manual deliberada, fuzz com **oráculo independente**, paridade Python ↔ TypeScript | **401** pytest, **146/146** mutações, fuzz de **8.000** passos com **26/26** eventos iguais ao oráculo, **222** Vitest |
| Como montar sem errar um fio? | guia 3D gerado do **mesmo JSON de pinagem** que o firmware usa, com guia de solda por fio | 21 fios, colisão e passagem sobre a placa testadas; **18 a 40** chamadas de desenho por estado |
| Como gerar a abertura do display sem Python? | decodificador GIF89a e conversor 1-bit em TypeScript puro, sob CSP sem `unsafe-eval` | `.bin` **igual byte a byte** ao do conversor em Python; `tracks.json` com **32/32** casos iguais em Python e Zod |

**Em duas frases:** tudo o que é computável (cruzamento, volta, melhor, gap) vem de funções puras sobre inteiros, testadas no PC contra um oráculo que sabe a resposta por fórmula; a tela, o cartão e o GPS ficam atrás de interfaces finas. O site é o manual de montagem e a central do aparelho, e não tem dado próprio: lê o mesmo arquivo de pinagem e valida o mesmo contrato de pistas do firmware.

---

## Telas

![Central: o GIF autoral da bandeira vira .bin de 1 bit, o simulador toca a abertura e o OLED da placa 3D espelha o visor](assets/demo-oled-conversor.gif)

*Central do aparelho: a abertura procedural (o kart cruzando a bandeira) toca ao abrir; um GIF autoral sintético (bandeira e cronômetro, desenhado em Pillow) vira `.bin` de 1 bit no navegador e, com o espelho ligado, toca no OLED da placa 3D.*

| | |
|---|---|
| ![Herói do guia: título à esquerda e a placa ESP32 de 30 pinos em 3D com os módulos e a ilha de 5 V](assets/hero-3d.png) | ![Guia de solda do fio TX2 para o RX do NEO-M8N aberto sobre a cena 3D esmaecida](assets/inspetor-solda.png) |
| **Guia 3D:** 40% editorial, 60% palco; ESP32 30 pinos, NEO-M8N, SH1106, MicroSD, botão e capacitores | **Guia de solda:** origem exata, régua da fileira, bitola, comprimento e quatro passos por fio |
| ![Simulador de pista com o visor SH1106 mostrando a volta correndo, o botão GPIO 27 e o teclado de pista](assets/simulador-oled.png) | ![Modo Bancada com o diagrama ortogonal de topo e o filtro por módulo](assets/modo-bancada.png) |
| **Simulador:** visor 128×64 em escala inteira, botão GPIO 27 e as regras do firmware | **Modo Bancada:** diagrama SVG ortogonal e checklist de continuidade salvo no navegador |
| ![Conversor GIF para .bin com o visor 1-bit, a telemetria e os controles de gama e piso preto](assets/central-gif.png) | ![Gerenciador do tracks.json com a prévia 2D da linha de chegada e a lista de pistas](assets/central-pistas-csv.png) |
| **Conversor GIF → `.bin`:** 36 quadros, 36.868 B, a mesma conta do conversor em Python | **Pistas:** criar por A/B ou por centro + rumo + largura, prévia 2D e exportação validada |

![Analisador de sessão com o selo de exemplo sintético, os indicadores, o gráfico de evolução e a tabela de voltas](assets/central-sessoes.png)

*Sessões: o analisador abre com um exemplo **sintético** e selado como tal (as coordenadas do kartódromo no exemplo não foram medidas). Todas as imagens deste documento foram capturadas no Chrome headless, só da página do app; nenhuma usa mídia de terceiros.*

---

## 1. O problema e as restrições físicas

Um cronômetro de volta para kart alugado: preso no volante, ligado num power bank, sem celular, sem internet e sem nada instalado na pista. Primeiro uso previsto: Kartódromo Granja Viana.

| Restrição | Consequência no projeto |
|---|---|
| **Sem infraestrutura na pista** | A linha de chegada vem de um `tracks.json` no cartão ou nasce sozinha (Auto-Linha); o sentido de giro é descoberto na primeira passagem |
| **GPS a 10 Hz** | A 50 km/h o kart anda 1,4 m entre amostras. Contar "na amostra seguinte" erraria até 100 ms; por isso o instante é interpolado. O módulo sai de fábrica falando NMEA (texto) a 9600 bps; o firmware o reconfigura para UBX binário a 115200 bps e 10 Hz (`UBX-NAV-PVT`: posição, velocidade, rumo, hora, precisão e satélites numa mensagem só, com checksum Fletcher-8) |
| **`float32` do ESP32** | 24 bits de mantissa: na latitude de São Paulo o passo do `float32` é de 21 cm, na longitude 39 cm. Medido: converter graus absolutos para `float32` erra até **0,38 m**; metros absolutos, **0,88 m**; um MicroPython com float de 30 bits (`MICROPY_OBJ_REPR_C`), **1,67 m**. Sem ruído nenhum de GPS, isso leva o cruzamento de 0,96 ms para 7,9 ms |
| **Inteiro pequeno de 31 bits do MicroPython** | Acima de 2³⁰ o inteiro aloca no heap; raio máximo de 900 m e linha de até 40 m foram dimensionados para o laço de 10 Hz nunca passar disso (um teste confere com as constantes) |
| **SH1106, não SSD1306** | RAM de 132 colunas com o painel a partir da coluna 2: o driver grava com esse deslocamento. **I2C a 400 kHz obrigatório**: um quadro de 1 KB leva ≈ 25 ms; a 100 kHz seriam ≈ 100 ms e o laço de 10 Hz travaria |
| **Partida do motor e vela** | Brownout: capacitores de 1000 µF e 100 nF entre VIN e GND. EMI no I2C: `OSError` vira reinicialização do barramento e nova tentativa, sem derrubar o laço. Watchdog de 5 s |
| **Cartão SD que pode falhar** | Cada volta abre, escreve, faz `flush` e fecha; cartão ausente cai para a flash interna no mesmo formato |

---

## 2. Arquitetura de software e disciplina de engenharia

```mermaid
flowchart LR
    SAT[Satélites] --> GPS[NEO-M8N<br/>10 Hz UBX-NAV-PVT]
    GPS -- UART2 115200 --> P[gps_parser<br/>bytes → amostra]
    P --> M[lap_engine<br/>inteiros 10⁻⁷ grau]
    M --> U[ui_model<br/>linhas de tela]
    U --> D[display_ui] -- I2C 400 kHz --> O[SH1106 128×64]
    M --> L[sd_logger] -- SPI --> SD[(MicroSD<br/>CSV por volta)]
    J[(hardware/pinout_30pin.json)] -.-> CFG[config do firmware]
    J -.-> WEB[guia 3D e central]
```

- **Núcleo puro, provado por AST.** Os seis módulos do núcleo (configuração, parser, motor de voltas, pistas, modelo de interface e mensagens de configuração do GPS) não importam `machine`, `utime`, `framebuf` nem terceiros. Um teste lê a árvore sintática e outro importa o núcleo com os módulos de hardware bloqueados. O hardware entra por parâmetro, então os mesmos módulos rodam no PC com dublês e no ESP32.
- **Compatibilidade com o MicroPython sem placa.** O `mypy --strict` verde no CPython não prova que o módulo carrega no ESP32: lá não existe `typing` e uma anotação como `list[int] | None` pode ser avaliada ao carregar. Toda anotação não nativa fica entre aspas, `Any` só existe sob `TYPE_CHECKING = False`, e um teste varre a AST de todo o firmware (e se autotesta com exemplos proibidos para não passar vazio).
- **Fonte única do hardware.** `hardware/pinout_30pin.json` define pinos, pinos proibidos, ligações, alimentação e passivos. Um teste reprova se a configuração do firmware divergir; o site importa o mesmo arquivo e o valida com Zod estrito.
- **Três camadas de pista.**
  1. **`tracks.json`:** pistas cadastradas com a linha A→B e um raio de detecção; contrato fechado (chave desconhecida reprova o arquivo inteiro).
  2. **Auto-Lock de sentido:** o sinal do produto vetorial na primeira passagem válida grava o sentido; cruzamento no sentido oposto é contramão e é ignorado.
  3. **Auto-Linha:** sem pista por perto, 1,5 s acima de 35 km/h com o rumo variando menos de 8° cria uma linha de 24 m perpendicular ao rumo. A **1ª volta válida** prova que o circuito fecha e a linha vira pista do `tracks.json` (`verificado: false`, `origem: auto`).
- **Persistência atômica.** A gravação da Auto-Linha segue `temporário → flush → close → rename`; se o sistema de arquivos não substituir o destino no `rename`, o antigo vira `.bak` antes da troca e o boot lê o `.bak` se a energia cair no meio. Uma tentativa por sessão; um arquivo existente fora do contrato nunca é sobrescrito; nenhum erro de disco sai do laço.
- **Falha fechada.** Amostra sem 3D fix, com menos de 6 satélites ou `hAcc` acima de 5 m não conta; buraco de sinal acima de 2 s descarta a volta em andamento em vez de "consertá-la".

---

## 3. Matemática da cronometragem e dot art de 1 bit

### 3.1 Projeção local e ponto fixo

A pista cabe em poucas centenas de metros; em 600 m a curvatura da Terra desvia menos de 3 cm de um plano. A origem é o ponto médio da linha, calculado em inteiros. Cada amostra vira centímetros por **subtração inteira primeiro** e escala depois:

```
dlat = lat − lat0        dlon = lon − lon0            (inteiros, 10⁻⁷ grau)
y_cm = (dlat · k_lat + 5000) // 10000                 k_lat ≈ 11075 na latitude da pista
x_cm = (dlon · k_lon + 5000) // 10000                 k_lon ≈ 10206 (WGS84, calculado uma vez por pista)
```

### 3.2 Produto vetorial e interpolação

O passo entre duas amostras é `P0 → P1` (vetor `s`); a linha é `A → B` (vetor `r`). Com `q = A − P0`:

```
d = cross(s, r)      tn = cross(q, r)      un = cross(q, s)
cruza se 0 < tn ≤ d e 0 ≤ un ≤ d      (depois de tornar d positivo; tudo em inteiros, sem dividir)
t_cruzamento = t_anterior + dt · tn // d
```

O sinal original de `d` é o sentido do cruzamento. O `t` é aberto em 0 para um ponto exatamente sobre a linha contar uma vez só.

### 3.3 O erro: algoritmo contra ruído do GNSS

| Ruído de posição por eixo | Erro de cruzamento (20 m/s, circuito sintético, CPython) |
|---|---|
| 0 | ≤ 1 ms (interpolação; ≤ 3 ms em 12 ângulos de circuito) |
| 5 cm | 4,6 ms |
| 10 cm | 8,6 ms |
| 20 cm | 15,6 ms |
| 50 cm | 45 ms |
| 1 m | 91 ms |

A interpolação é exata em reta; o que sobra é ruído ÷ velocidade. A meta de ±15 ms só vale para o conjunto se o ruído real do módulo ficar abaixo de ~10 cm por eixo, **o que não foi medido**.

### 3.4 O relógio do GPS

O `iTOW` volta a zero a cada semana GPS. O motor nunca subtrai dois `iTOW` direto: acumula `dt = (itow − anterior) mod 604.800.000`, descarta `dt = 0` (repetida) e `dt` maior que meia semana (voltou no tempo). Um teste põe a virada da semana no meio da corrida e exige o mesmo resultado.

### 3.5 Dot art de 1 bit em 1 KB de RAM

Imagem em tons de cinza → autocontraste → piso preto → gama → encaixe em 128×64 → **Bayer 4×4** (o pixel acende quando `v·32 > (2b+1)·255`) → `MONO_HLSB` (8 pixels por byte, o da esquerda no bit 7). O arquivo é `[largura, altura, quadros, atraso/10 ms]` mais os quadros, e o player do firmware lê **um quadro por vez** para o mesmo `bytearray(1024)`: a animação custa 1 KB fixo e nunca toca com o cronômetro correndo.

---

## 4. Guia visual 3D e central, 100% no navegador

### 4.1 Estética e acessibilidade

- **Híbrida industrial/editorial:** faixas claras de estúdio técnico (`#F3F3F0`) para ler e montar, faixas escuras de painel de instrumento (`#0B0C0F`) para operar o aparelho, um único acento laranja (`#E85D04` no claro, `#FF6B1A` no escuro). Na central, o cabeçalho e o fundo da página também escurecem.
- **Contraste medido por teste:** todo par de texto e fundo usado passa de 4,5:1 e os textos secundários de 6:1. Hierarquia por cor, nunca por opacidade (`opacity: 0,42` tinha derrubado um texto para 2,9:1).
- **Controles próprios** (deslizante, chave, checkbox, área de arquivo) que continuam sendo `input` de verdade para teclado e leitor de tela.

### 4.2 Cena 3D

- **PBR procedural:** `RoomEnvironment` pelo PMREM, tone mapping ACES, serigrafia dos 30 pinos e gravações desenhadas em `CanvasTexture`; **nenhuma imagem ou fetch externo**.
- **Orçamento escrito no código:** `InstancedMesh` para pinos e sombras, geometrias unidas por material, a **ilha de 5 V** (um tronco único da VIN até uma fileira de ilhós, em vez de quatro fios saindo do mesmo pino): **18 a 40** chamadas de desenho por estado, teto de 60.
- **Fiação testada:** um roteador determinístico leva os 21 fios pelas laterais; um teste amostra as curvas e exige nenhum ponto sobre a placa e folga mínima de dois raios entre fios diferentes.
- **Zero `backdrop-filter` sobre o `<canvas>` WebGL:** etiquetas, dica e gaveta são superfícies sólidas (véu a 45%), travado por teste de CSS e pelo QA.
- **Sem WebGL 2 ou com o contexto perdido**, o palco vira um diagrama SVG 2D clicável. O pacote `three` vai num chunk carregado sob demanda.

### 4.3 Central do aparelho

- **GIF → `.bin`:** decodificador GIF87a/GIF89a em TypeScript puro (LZW de 2 a 12 bits com o caso `KwKwK`, entrelaçamento, transparência, descarte 0 a 3, limites contra arquivo hostil) e conversor com a aritmética do Pillow passo a passo (cinza em ponto fixo, `round` do Python, Lanczos em ponto fixo de 22 bits). Um teste compara o `.bin` com o do conversor em Python **byte a byte**, em 128×64 e 64×48.
- **`tracks.json`:** importar do cartão, criar por A/B ou centro + rumo + largura, prévia 2D e exportação, tudo validado no mesmo contrato do firmware. Uma fixture única de **32 casos** é lida pelo pytest e pelo Vitest: se um lado afrouxar, o teste daquele lado falha.
- **Simulador do aparelho:** botão do GPIO 27 (clique, 1 s, 2 s) e menu portados do modelo de interface do firmware, conferidos por um roteiro que o próprio Python gera; o OLED da placa 3D pode espelhar o visor.
- **Sessões:** o analisador lê o `sessao_XXX.csv` do cartão, recusa a primeira linha fora do formato dizendo qual e recalcula melhor volta, média, consistência e gaps.
- **CSP estrita:** `script-src 'self'`, sem `unsafe-eval` (o Zod roda em modo `jitless`), nenhum `data:` em fonte ou script. Nenhum arquivo sai do navegador.

---

## 5. Resultados medidos

| Medida | Valor | Condição |
|---|---|---|
| Testes do firmware e ferramentas (`pytest`) | **401** passaram, 0 pulados | CPython 3.13, dublês de hardware; pular teste é falha do gate |
| Mutação manual | **146 de 146** mortas | Cada mutação quebra o código, o pytest precisa falhar, o arquivo volta byte a byte (SHA-256 conferido) |
| Fuzz do motor de voltas | **8.000** passos, **26/26** eventos iguais ao oráculo | Semente fixa; ruído, furos de sinal, duplicatas, virada de semana; oráculo analítico independente |
| Testes do site (Vitest) | **222** passaram em 15 arquivos | jsdom e Node |
| Arquitetura e estilo | Steiger (Feature-Sliced Design) **0 exceções**; ESLint **0 avisos**; `mypy --strict`, `ruff` limpos | Gate único depois da última edição |
| Chamadas de desenho | **18 a 40** por estado | Teto 60, orçado 40; medido em SwiftShader |
| Bundle inicial | **440,16 kB** (gzip **138,65 kB**) | Vite 8 |
| Chunk 3D (sob demanda) | **654,83 kB** (gzip **168,59 kB**) | Só carrega se houver WebGL 2 |
| axe-core | **0 violações em 80 estados** | 3 páginas × 360, 768 e 1280 px × movimento normal e reduzido (18 combinações) mais 1440 e 1920 px |
| CSP, console, rolagem | **0** violações, **0** erros, **0** rolagem horizontal | Build real servido com a CSP ativa |
| Paridade | `.bin` byte a byte; **32/32** casos do `tracks.json` | Python ↔ TypeScript/Zod |

---

## 6. O que ainda não está provado

- **Nada rodou no hardware.** Nenhum byte real do NEO-M8N, nenhum pixel num SH1106, nenhum arquivo num cartão. O firmware foi exercitado só em CPython com dublês; a compatibilidade com o MicroPython é provada por AST, não por importação num interpretador real.
- **Escrita atômica no VFS real.** A troca `temporário → rename` com `.bak` foi provada com um sistema de arquivos em memória; o `rename` do FAT32 e do LittleFS do MicroPython não foi executado.
- **Ruído real do GNSS.** A tabela da seção 3.3 usa ruído gaussiano sintético. O ruído do módulo na pista, o multicaminho e as coordenadas reais do kartódromo (o exemplo do repositório não foi medido) estão em aberto.
- **Configuração do módulo.** As mensagens de configuração seguem o manual do u-blox 8; falta conferir que um módulo original (e não um clone) as aceita.
- **O site** foi medido só no Chrome headless com renderização por software (SwiftShader): sem GPU física no QA automatizado, sem Lighthouse, sem leitor de tela real, sem Safari nem Firefox. Nessa renderização medi uma pausa de cerca de 2 s no primeiro quadro do palco quando ele volta à tela.
- **Defeito conhecido no build publicado:** com o espelho ligado e o simulador parado num texto fixo, o OLED da placa 3D volta ao ciclo de demonstração em vez de repetir o visor (a animação de abertura espelha certo). Registrado para a próxima sessão.

---

## Ficha técnica

| | |
|---|---|
| **Tipo** | **Projeto pessoal** (estudo e portfólio); código-fonte em repositório privado |
| **Hardware alvo** | ESP32 DOIT DevKit V1 (30 pinos, WROOM-32), u-blox NEO-M8N, OLED SH1106 1,3 pol, leitor MicroSD, botão no GPIO 27 |
| **Firmware** | MicroPython; núcleo puro testado em CPython 3.13 com pytest, mypy `--strict` e ruff |
| **Site** | React 19, TypeScript estrito, Vite 8, Three.js 0.187, Zod 4 `jitless`, Tailwind 4, Vitest, Steiger; publicado só como build estático |
| **Licenças do site** | Os pacotes compilados e as fontes (SIL OFL 1.1) estão listados em [`LICENCAS-TERCEIROS.txt`](https://gabriel-nux.github.io/kart-lap-timer-showcase/LICENCAS-TERCEIROS.txt) |
| **Contato** | [LinkedIn](https://www.linkedin.com/in/gabriel-berlofa-b65a31431/) · [Portfólio](https://gabriel-nux.github.io/) · [GitHub](https://github.com/Gabriel-nux) |
