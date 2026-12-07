<div align="center">

<img src="assets/banner.svg" width="100%" alt="GeraldinhoGaucho: robô de Robocode com Wave Surfing e GuessFactor Targeting">

<br>

<a href="#como-rodar"><img src="https://img.shields.io/badge/Java-8%2B-002776?style=for-the-badge&logo=openjdk&logoColor=FFDF00" alt="Java 8+"></a>
<a href="https://robocode.sourceforge.io"><img src="https://img.shields.io/badge/Robocode-AdvancedRobot-009C3B?style=for-the-badge&labelColor=002776" alt="Robocode AdvancedRobot"></a>
<img src="https://img.shields.io/badge/Modo-1v1-FFDF00?style=for-the-badge&labelColor=009C3B" alt="Modo 1v1">
<img src="https://img.shields.io/badge/Copa-2026-009C3B?style=for-the-badge&labelColor=FFDF00" alt="Copa 2026">

<br><br>

**Um robô que aprende com cada tiro que leva e com cada tiro que erra.**<br>
Feito para duelos 1v1 em uma competição acadêmica de Robocode.

<br>

[**Sobre**](#sobre) &nbsp;·&nbsp;
[**Estratégias**](#estratégias) &nbsp;·&nbsp;
[**Ciclo de decisão**](#ciclo-de-decisão) &nbsp;·&nbsp;
[**Como rodar**](#como-rodar) &nbsp;·&nbsp;
[**Equipe**](#equipe)

</div>

<img src="assets/divisor.svg" width="100%" alt="">

## Sobre

O **GeraldinhoGaucho** é um `AdvancedRobot` para o [Robocode](https://robocode.sourceforge.io) clássico, o jogo em que você programa um tanque em Java e o coloca para lutar contra outros. Ele não segue um roteiro fixo: a cada round guarda **onde o inimigo mira** e **para onde o inimigo foge**, e usa essas estatísticas para desviar e acertar cada vez melhor.

Ele foi escrito em junho de 2026, em plena Copa do Mundo, e entra em campo com as cores da seleção: **corpo verde, canhão amarelo e radar azul** (está lá no `run()`).

<div align="center">
<img src="assets/ficha-tecnica.svg" width="100%" alt="Ficha técnica: 47 bins de esquiva, 20 segmentos de surf, 33 GuessFactors, 6 eixos na mira, tiro máximo 3.0">
</div>

## Estratégias

<table>
<tr>
<td width="33%" align="center" valign="top">
<img src="assets/icone-surf.svg" width="88" alt=""><br>
<h3>Wave Surfing</h3>
<p align="left">Cada queda de energia do inimigo entre 0.1 e 3.0 vira uma <b>onda</b> que se expande a partir do ponto de disparo. O robô simula o próprio movimento quadro a quadro nos dois sentidos e escolhe o lado onde, historicamente, menos levou tiro.</p>
</td>
<td width="33%" align="center" valign="top">
<img src="assets/icone-mira.svg" width="88" alt=""><br>
<h3>GuessFactor Targeting</h3>
<p align="left">A cada scan sai uma <b>onda virtual</b> do canhão. Quando ela alcança o inimigo, o robô anota o quanto ele se desviou dentro do ângulo máximo de fuga. O tiro vai para o fator mais frequente.</p>
</td>
<td width="33%" align="center" valign="top">
<img src="assets/icone-segmentacao.svg" width="88" alt=""><br>
<h3>Segmentação</h3>
<p align="left">As estatísticas não ficam num balde só: são separadas por <b>distância, velocidade lateral, aceleração, tempo desde a última mudança de velocidade e proximidade da parede</b>, para pegar padrões que só aparecem em certas situações.</p>
</td>
</tr>
</table>

<details>
<summary><b>Detalhes do movimento (Wave Surfing)</b></summary>
<br>

| Etapa | Como funciona no código |
| :-- | :-- |
| Detectar o tiro | `onScannedRobot` compara a energia atual do inimigo com a anterior. Queda entre `0.09` e `3.01` é tratada como disparo e vira uma `EnemyWave` com velocidade `20 - 3 × potência`. |
| Prever a posição | `predictPosition` reproduz a física da engine (`Rules.ACCELERATION`, `Rules.DECELERATION`, `Rules.getTurnRateRadians`, `Rules.MAX_VELOCITY`) até a onda alcançar o robô, para os dois sentidos. |
| Medir o perigo | `checkDanger` converte a posição prevista num bin de 0 a 46, soma os bins vizinhos com pesos `1 / 0.5 / 0.25` e divide pela distância à 4ª potência. |
| Fugir da parede | `wallSmoothing` gira o ângulo de 0.05 rad em 0.05 rad até que um ponto 160 px à frente caia dentro da arena (margem de 18 px). |
| Aprender | Ao levar um tiro, `logHit` reforça o bin atingido e espalha o reforço para segmentos parecidos, com fator de esquecimento `0.85`. |
| Tiro contra tiro | Se duas balas se chocam (`onBulletHitBullet`), a onda correspondente é descartada para não poluir as estatísticas. |

A tabela de surf tem formato `[4 distâncias][5 velocidades laterais][47 bins]` e é `static`, ou seja, o aprendizado continua de um round para o outro dentro da mesma batalha.

</details>

<details>
<summary><b>Detalhes da mira (GuessFactor Targeting)</b></summary>
<br>

- O ângulo máximo de fuga é `asin(8 / velocidadeDaBala)`. O GuessFactor é o desvio real do inimigo dividido por esse ângulo, de `-1` a `+1`, mapeado num vetor de **33 posições** (a posição 0 guarda o peso acumulado).
- Existem duas tabelas de mira consultadas juntas: uma **normal**, mais fina, e uma **rápida**, com faixas mais largas, que aprende mais depressa no começo da batalha. As duas usam os mesmos 6 eixos: aceleração, velocidade lateral, tempo desde a última mudança de velocidade, distância à parede à frente, distância à parede atrás e distância ao inimigo.
- Ondas de balas disparadas de verdade pesam **5** no aprendizado; ondas puramente virtuais pesam **1**.
- O canhão só aplica a correção do GuessFactor quando está quase pronto para atirar. No resto do tempo ele fica apontado direto para o inimigo.

| Situação | Potência do tiro |
| :-- | :--: |
| Padrão | `1.9` |
| Inimigo a menos de 240 px | `3.0` |
| Limite pela energia do inimigo | no máximo `energiaInimigo / 4` |
| Limite pela própria energia | no máximo `minhaEnergia / 2` |

</details>

## Ciclo de decisão

Tudo acontece dentro de `onScannedRobot`, a cada vez que o radar trava no inimigo:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"lineColor": "#009C3B"}}}%%
flowchart LR
    A([Radar trava<br/>no inimigo]):::azul --> B[Energia caiu?<br/>cria EnemyWave]:::amarelo
    B --> C[Atualiza ondas<br/>e calcula perigo]:::amarelo
    C --> D[Surf + wall<br/>smoothing]:::verde
    D --> E[Cria GunWave e<br/>atualiza estatísticas]:::amarelo
    E --> F[Escolhe o melhor<br/>GuessFactor]:::amarelo
    F --> G([Gira o canhão<br/>e atira]):::azul
    G -. próximo scan .-> A

    classDef azul fill:#002776,stroke:#002776,color:#FFFFFF,font-weight:bold
    classDef verde fill:#009C3B,stroke:#007A2E,color:#FFFFFF,font-weight:bold
    classDef amarelo fill:#FFDF00,stroke:#E0C200,color:#002776
```

## Como rodar

### 1. Pré-requisitos

| Você precisa de | Observação |
| :-- | :-- |
| **Java 8 ou mais novo** | Prefira um JDK, que já traz o `javac`. Para compilar pelo editor do próprio Robocode é preciso Java 17 ou mais novo. |
| **Robocode clássico** | Baixe o instalador `robocode-x.y.z-setup.jar` no [SourceForge](https://sourceforge.net/projects/robocode/files/robocode/) ou nos [releases do GitHub](https://github.com/robo-code/robocode/releases). Não confunda com o *Robocode Tank Royale*, que é outro jogo. |

### 2. Instale o Robocode

```bash
java -jar robocode-x.y.z-setup.jar
```

Siga o instalador. Os exemplos abaixo usam a pasta padrão: `C:\robocode` no Windows e `~/robocode` no Linux e no macOS.

### 3. Compile o robô

O robô está no pacote `ccgmjg` (as iniciais de Caio, Gabriel e João Guilherme), então o `.class` precisa ficar em `robocode/robots/ccgmjg/`. Escolha um dos caminhos:

<details open>
<summary><b>Pelo terminal (recomendado)</b></summary>
<br>

**Windows (PowerShell)**

```powershell
git clone https://github.com/gabrielmarcone/GeraldinhoGaucho-robocode.git
cd GeraldinhoGaucho-robocode
javac -encoding UTF-8 -cp C:\robocode\libs\robocode.jar -d C:\robocode\robots GeraldinhoGaucho.java
```

**Linux / macOS**

```bash
git clone https://github.com/gabrielmarcone/GeraldinhoGaucho-robocode.git
cd GeraldinhoGaucho-robocode
javac -encoding UTF-8 -cp ~/robocode/libs/robocode.jar -d ~/robocode/robots GeraldinhoGaucho.java
```

O `-d` já cria a pasta `ccgmjg/` com as três classes: `GeraldinhoGaucho`, `GeraldinhoGaucho$EnemyWave` e `GeraldinhoGaucho$GunWave`.

</details>

<details>
<summary><b>Pelo editor do Robocode (sem terminal)</b></summary>
<br>

1. Crie a pasta `robots/ccgmjg/` dentro da instalação do Robocode e copie o `GeraldinhoGaucho.java` para lá.
2. Abra o Robocode e vá em **Robot → Source Editor**.
3. No editor, **File → Open** e escolha o arquivo copiado.
4. **Compiler → Compile**. Se aparecer *Compiled successfully*, está pronto.

</details>

### 4. Monte uma batalha

1. Abra o Robocode (`robocode.bat` no Windows, `robocode.sh` no Linux, `robocode.command` no macOS).
2. **Battle → New**.
3. Selecione **`ccgmjg.GeraldinhoGaucho*`** e clique em **Add ->**. O asterisco indica que é uma versão em desenvolvimento, compilada fora de um `.jar`.
4. Adicione um adversário, ajuste o número de rounds na aba **Rules** e clique em **Start Battle**.

Como o robô aprende ao longo da batalha, ele rende mais em partidas longas. Use **pelo menos 10 rounds**; 35 é um bom número para ver o aprendizado funcionando.

Adversários que já vêm com o Robocode e testam coisas diferentes:

| Adversário | O que ele testa |
| :-- | :-- |
| `sample.SittingDuck` | Fica parado. Serve para conferir se a mira está funcionando. |
| `sample.Walls` | Anda colado nas paredes. Bom teste para o GuessFactor perto das bordas. |
| `sample.SpinBot` | Anda em círculos atirando sem parar. Testa o surf contra muitos tiros. |
| `sample.Crazy` | Movimento errático. Mostra como a mira lida com quem não tem padrão. |
| `sample.RamFire` | Vem para cima e tenta bater. Testa o jogo em distância curta, com tiro 3.0. |

<details>
<summary><b>Rodar sem interface gráfica (várias batalhas em sequência)</b></summary>
<br>

Crie um arquivo `battles/geraldinho.battle` dentro da pasta do Robocode:

```properties
robocode.battleField.width=800
robocode.battleField.height=600
robocode.battle.numRounds=35
robocode.battle.gunCoolingRate=0.1
robocode.battle.rules.inactivityTime=450
robocode.battle.hideEnemyNames=true
robocode.battle.selectedRobots=ccgmjg.GeraldinhoGaucho*,sample.Walls
```

E rode, a partir da pasta do Robocode:

```bash
# Windows
robocode.bat -battle battles\geraldinho.battle -nodisplay -nosound -results resultado.txt

# Linux / macOS
./robocode.sh -battle battles/geraldinho.battle -nodisplay -nosound -results resultado.txt
```

O placar final fica em `resultado.txt`. O mesmo arquivo `.battle` também abre pela interface em **Battle → Open**.

</details>

<details>
<summary><b>Problemas comuns</b></summary>
<br>

| Sintoma | Solução |
| :-- | :-- |
| O robô não aparece na lista | Confira se os `.class` estão em `robots/ccgmjg/` e use **Options → Clean robot cache**. |
| `UnsupportedClassVersionError` | O `javac` é mais novo que o Java que roda o Robocode. Compile com `--release 8` ou use o mesmo Java nos dois. |
| `package robocode does not exist` | O caminho do `robocode.jar` no `-cp` está errado. Ele fica em `libs/` dentro da instalação. |
| Editor interno não compila | O compilador embutido precisa de Java 17 ou mais novo. Atualize o Java ou compile pelo terminal. |

</details>

## Estrutura do repositório

```text
GeraldinhoGaucho-robocode/
├── GeraldinhoGaucho.java   código completo do robô (pacote ccgmjg)
├── assets/                 imagens deste README
└── .vscode/settings.json   aponta o VS Code para o robocode.jar
```

O `.vscode/settings.json` espera o Robocode em `C:\robocode`. Se o seu estiver em outro lugar, ajuste o caminho para o VS Code reconhecer a API.

## Equipe

<div align="center">
<img src="assets/escalacao.svg" width="100%" alt="Escalação">
<br><br>
<table>
<tr>
<td align="center" width="220">
<a href="https://github.com/ccaiomatos">
<img src="https://images.weserv.nl/?url=github.com/ccaiomatos.png&w=240&h=240&fit=cover&mask=circle&maxage=7d" width="120" alt="Foto de Caio Cordeiro Matos"><br>
<sub><b>Caio Cordeiro Matos</b></sub>
</a><br>
<a href="https://github.com/ccaiomatos"><img src="https://img.shields.io/badge/@ccaiomatos-009C3B?style=flat-square&logo=github&logoColor=white" alt="GitHub de Caio"></a>
</td>
<td align="center" width="220">
<a href="https://github.com/gabrielmarcone">
<img src="https://images.weserv.nl/?url=github.com/gabrielmarcone.png&w=240&h=240&fit=cover&mask=circle&maxage=7d" width="120" alt="Foto de Gabriel Marcone Magalhães Santos"><br>
<sub><b>Gabriel Marcone Magalhães Santos</b></sub>
</a><br>
<a href="https://github.com/gabrielmarcone"><img src="https://img.shields.io/badge/@gabrielmarcone-FFDF00?style=flat-square&logo=github&logoColor=002776&labelColor=FFDF00" alt="GitHub de Gabriel"></a>
</td>
<td align="center" width="220">
<a href="https://github.com/joaoguilhermedss">
<img src="https://images.weserv.nl/?url=github.com/joaoguilhermedss.png&w=240&h=240&fit=cover&mask=circle&maxage=7d" width="120" alt="Foto de João Guilherme dos Santos Souza"><br>
<sub><b>João Guilherme dos Santos Souza</b></sub>
</a><br>
<a href="https://github.com/joaoguilhermedss"><img src="https://img.shields.io/badge/@joaoguilhermedss-002776?style=flat-square&logo=github&logoColor=white" alt="GitHub de João Guilherme"></a>
</td>
</tr>
</table>
</div>

<img src="assets/divisor.svg" width="100%" alt="">

<div align="center">
<sub>Feito em Java durante a Copa do Mundo de 2026.</sub>
</div>
