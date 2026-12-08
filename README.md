# Cápsula em Pânico — ECS no navegador

Um jogo de sobrevivência no estilo *survivors* (hordas que crescem, tiro automático, upgrades a cada nível) feito em **um único arquivo HTML**, para mostrar na prática o padrão **ECS — Entity Component System**.

O herói é uma cápsula em pânico, os inimigos são insetos, e o mundo é infinito: matas, ruínas e cemitérios gerados conforme você anda. Tudo é desenhado em 3D com [Three.js](https://threejs.org/) e passa por um filtro que converte a imagem em **caracteres ASCII**.

---

## Sumário

1. [Como rodar](#como-rodar)
2. [Como jogar](#como-jogar)
3. [O que é ECS](#o-que-é-ecs)
4. [Como o ECS é usado neste jogo](#como-o-ecs-é-usado-neste-jogo)
5. [O que fica fora do ECS (e por quê)](#o-que-fica-fora-do-ecs-e-por-quê)
6. [Quando usar ECS — e quando não usar](#quando-usar-ecs--e-quando-não-usar)
7. [Mapa do código](#mapa-do-código)
8. [Ajustes rápidos](#ajustes-rápidos)
9. [Limitações conhecidas](#limitações-conhecidas)

---

## Como rodar

O jogo é um arquivo estático, mas precisa ser servido por HTTP (módulos ES não carregam via `file://`):

```bash
cd ecs-navegador
python -m http.server 8000
```

Abra **http://localhost:8000**. É preciso internet na primeira carga: Three.js e bitECS vêm de CDN (jsDelivr), sem etapa de build e sem `npm install`.

## Como jogar

| Tecla | Ação |
|---|---|
| **WASD** / setas | andar (o jogo começa no primeiro passo) |
| **1 / 2 / 3** ou clique | escolher um upgrade |
| **R** | reiniciar |

- O herói **atira sozinho** no inimigo mais próximo que está **na tela**.
- Inimigos mortos soltam **gemas de XP**; o ímã puxa as que estão perto. Cada nível oferece **3 upgrades** (dano, cadência, projéteis extras, perfuração, lâminas orbitando, pulso em área, velocidade, ímã, vida).
- A cada 40 s surge um **baú** perto de você (ponto amarelo no minimapa): pegue-o para um upgrade grátis.
- Os inimigos chegam com o tempo: **bug**; **corredor** (rápido, aos 40 s); **tanque** (lento e resistente, aos 90 s); **divisor** (vira 2 bugs ao morrer, aos 120 s).
- Troncos, colunas, muros e túmulos **bloqueiam a passagem** (sua e dos inimigos, que contornam). Grama e arbustos não.
- O recorde de tempo fica salvo no navegador (`localStorage`).

---

## O que é ECS

ECS é um jeito de organizar o código de um jogo (ou de qualquer simulação) em **três peças**:

| Peça | O que é | Exemplo neste jogo |
|---|---|---|
| **Entidade** | só um número (um ID). Não tem dados nem comportamento. | o herói é a entidade `P`; cada inseto, tiro e gema é outra |
| **Componente** | um pacote de **dados**, sem lógica | `Position { x, y }`, `Velocity { x, y }`, `Health { hp, max }` |
| **Sistema** | uma **função** que roda todo frame sobre as entidades que têm certos componentes | `moveSystem`: para todo mundo com `Position` + `Velocity`, soma a velocidade na posição |

O que uma entidade **é** depende apenas de **quais componentes ela tem**:

| Entidade | Componentes |
|---|---|
| herói | `Position` `Radius` `Health` `Player` `Gun` (+ `Orbit`, `Nova` com upgrades) |
| inseto | `Position` `Velocity` `Radius` `Health` `Enemy` (+ `Splits` no divisor) |
| tiro | `Position` `Velocity` `Bullet` |
| gema | `Position` `Velocity` `Gem` |
| partícula | `Position` `Velocity` `Particle` |

Repare que o `moveSystem` move insetos, tiros, gemas e partículas **sem saber o que cada um é**: ele só pede "quem tem `Position` e `Velocity`". Esse pedido se chama **query**:

```js
const moverQ = defineQuery([Position, Velocity]);

function moveSystem(dt) {
  for (const e of moverQ(world)) {
    Position.x[e] += Velocity.x[e] * dt;
    Position.y[e] += Velocity.y[e] * dt;
  }
}
```

### Por que isso é diferente de orientação a objetos

Na forma clássica, você criaria uma hierarquia: `Inimigo extends Personagem extends ObjetoDoJogo`. Cada ideia nova ("e se um inimigo também pudesse atirar?") vira uma briga com a árvore de classes.

No ECS você **combina** em vez de **herdar**. Um inimigo que atira é um inimigo que também tem `Gun`, e o `gunSystem` passa a cuidar dele sem mudar nada no resto.

### Por que é rápido

A biblioteca usada aqui ([bitECS](https://github.com/NateTheGreatt/bitECS)) guarda cada campo de componente num **array tipado contínuo**: todos os `Position.x` juntos, todos os `Position.y` juntos (*structure of arrays*). Um sistema percorre memória em sequência, sem pular entre objetos espalhados, e o processador adora isso. É por isso que centenas de inimigos, tiros e partículas rodam a 60 fps num único arquivo.

### O que é difícil

- **Separar dados de lógica**: dá vontade de colocar um método `inimigo.morrer()`; no ECS, morrer é o `deathSystem` encontrando quem tem `Health.hp <= 0`.
- **Escolher o tamanho dos componentes**: `Enemy` com tudo dentro, ou `Speed`, `Damage`, `Kind` separados? Componentes menores combinam melhor; maiores são mais simples de ler.
- **A ordem dos sistemas importa**: mover antes de checar colisão; checar morte depois de aplicar dano.

---

## Como o ECS é usado neste jogo

### Componentes

| Componente | Campos | Quem tem |
|---|---|---|
| `Position` | `x`, `y` | quase tudo |
| `Velocity` | `x`, `y` | o que se move sozinho |
| `Radius` | `r` | herói e inimigos (colisão) |
| `Health` | `hp`, `max` | herói e inimigos |
| `Player` | `speed`, `magnet` | herói |
| `Enemy` | `kind`, `dmg`, `speed`, `hurt`, `flash` | inimigos |
| `Splits` | *(tag, sem dados)* | divisor |
| `Bullet` | `dmg`, `pierce`, `life`, `last` | tiros |
| `Gem` | `xp` | gemas |
| `Blade` | `a` | lâminas orbitando |
| `Ring` | `r`, `max` | ondas (pulso, nível, baú) |
| `Particle` | `life`, `max`, `color` | estilhaços |
| `Gun`, `Orbit`, `Nova` | (as armas) | herói |

### Armas são componentes

Este é o exemplo mais claro do que o ECS facilita. Um upgrade de **arma nova** é literalmente um `addComponent`:

```js
orbita: { apply: () => {
  if (!hasComponent(world, Orbit, P)) addComponent(world, Orbit, P); // o herói "ganha" a arma
  Orbit.count[P]++;
} },
```

A partir daí o `orbitSystem` encontra o herói e as lâminas começam a girar. Nenhum `if (temLaminas)` espalhado pelo código.

### Tags

`Splits` é um componente **sem dados**, só uma marca. O divisor é um inseto comum com essa etiqueta; o `deathSystem` vê a etiqueta e cria 2 bugs quando ele morre.

### Sistemas, na ordem em que rodam

| # | Sistema | O que faz |
|---|---|---|
| 1 | `playerSystem` | move o herói pelas teclas |
| 2 | `spawnSystem` | cria inimigos em volta do herói, cada vez mais rápido |
| 3 | `seekSystem` | aponta a velocidade de cada inimigo para o herói |
| 4 | `moveSystem` | aplica `Velocity` em `Position`, para todos |
| 5 | `buildGrid` + `separationSystem` | grade espacial; inimigos não se sobrepõem |
| 6 | `sceneryCollisionSystem` | empurra herói e inimigos para fora do cenário sólido; inimigos escorregam para contornar |
| 7 | `gunSystem` | tiro automático no inimigo visível mais perto |
| 8 | `bulletSystem` | dano, perfuração e fim dos tiros (somem fora da tela) |
| 9 | `orbitSystem` / `novaSystem` | lâminas e pulso em área |
| 10 | `ringSystem` / `particleSystem` | ondas e estilhaços crescem, desaceleram e somem |
| 11 | `contactSystem` | dano no herói por contato; fim de jogo |
| 12 | `deathSystem` | inimigo sem vida → gema + estilhaços (+ 2 bugs, se `Splits`) |
| 13 | `gemSystem` / `chestSystem` | ímã, XP, níveis e baús |
| — | `renderSystem` | **lê** os componentes e posiciona os modelos 3D (não altera o jogo) |

Os sistemas de jogo param quando a partida está pausada (escolhendo upgrade) ou terminou. O `renderSystem` roda sempre, para as animações continuarem.

---

## O que fica fora do ECS (e por quê)

Nem tudo precisa ser entidade. Aqui, três coisas ficam de fora de propósito:

- **O cenário.** O mundo é dividido em pedaços de 500 px, e cada pedaço é **sorteado a partir da própria posição** (mesma posição → mesmo sorteio). Por isso árvores e ruínas não precisam existir na memória: quando você chega, o pedaço é recalculado igualzinho. Transformá-las em entidades exigiria criar e destruir milhares delas conforme você anda, só para guardar algo que a posição já define. A colisão, porém, **é** um sistema ECS: o `sceneryCollisionSystem` percorre as entidades e compara com os círculos do cenário.
- **A animação.** A ginga do herói, as patas dos insetos e o baú chacoalhando são *apresentação*: derivam do estado do jogo, mas não fazem parte dele. Ficam no render, num objeto `anim`.
- **O render.** Three.js, câmera, sombras e o filtro ASCII só **leem** o mundo. O `renderSystem` é um "sistema de leitura": percorre as queries e preenche um `InstancedMesh` por tipo (um único desenho para centenas de insetos).

---

## Quando usar ECS — e quando não usar

**Vale a pena quando:**

- há **muitas coisas parecidas** ao mesmo tempo (centenas de inimigos, tiros, partículas, unidades de um RTS, peças de uma simulação);
- os objetos **mudam de capacidade** em tempo de execução (ganhar uma arma, pegar fogo, ficar congelado: é só adicionar ou remover um componente);
- você quer **combinar comportamentos** livremente, sem uma árvore de herança;
- **desempenho** importa e os dados podem ficar em arrays contínuos.

**Provavelmente é exagero quando:**

- há **poucos objetos, todos diferentes** (um app de formulários, um jogo de cartas com meia dúzia de peças);
- o problema é de **interface** (botões, telas, menus): componentes de UI e estado reativo resolvem melhor;
- o projeto é pequeno e a equipe conhece bem orientação a objetos: a indireção do ECS custa legibilidade no começo.

**Regra prática:** se você se pega escrevendo `if (obj.tipo === 'x')` em todo lugar, ou duplicando lógica entre classes irmãs, ECS provavelmente ajuda. Se cada objeto é único e tem regras próprias, provavelmente não.

---

## Mapa do código

Tudo está em `index.html`, em seções marcadas com `// ====`:

| Seção | Conteúdo |
|---|---|
| **CONSTANTES** | números do jogo: velocidades, vidas, tipos de inimigo, câmera |
| **UPGRADES** | cada upgrade muda ou adiciona componentes ao herói |
| **COMPONENTES / QUERIES** | `defineComponent` e `defineQuery` |
| **MUNDO + ESTADO DA PARTIDA** | `newGame`, criação de inimigos e gemas, XP, ondas e estilhaços |
| **TELA = ÁREA VISÍVEL** | retângulo da câmera e grade espacial dos inimigos |
| **MUNDO PROCEDURAL** | sorteio dos pedaços (mata, ruína, cemitério) e colisores |
| **SISTEMAS** | todos os sistemas de jogo |
| **RENDER** | Three.js, filtro ASCII, modelos, animação do herói, `renderSystem` |
| **CENÁRIO (modelos)** | árvores, pinheiros, ruínas, túmulos; `renderScenery` |
| **CONTROLES** | teclado |
| **HUD / OVERLAY / MINIMAPA / CÂMERA** | textos na tela, minimapa e câmera inclinada |
| **LOOP PRINCIPAL** | a ordem dos sistemas, a cada frame |

Um bom caminho de leitura: `COMPONENTES` → `moveSystem` → `deathSystem` → o `LOOP PRINCIPAL`.

## Ajustes rápidos

Todas as constantes ficam no topo do `<script>` em `index.html`:

| Constante | O que muda |
|---|---|
| `ENEMY_KINDS` | tipos de inimigo: raio, vida, velocidade, dano, XP, cor e a partir de quando aparecem |
| `SPAWN_RATE`, `HP_SCALE` | quantos inimigos por segundo e quanta vida extra com o tempo |
| `PLAYER_*`, `MAGNET` | tamanho, velocidade, vida e ímã do herói |
| `GUN_RANGE`, `BULLET_*` | alcance e projéteis |
| `CHEST_EVERY`, `CHEST_DIST` | frequência e distância dos baús |
| `XP_NEED` | XP necessária por nível |
| `CHUNK` | tamanho de cada pedaço do cenário |
| `TILT`, `ZOOM` | inclinação (0 = vista de cima) e aproximação da câmera |
| `ASCII_CELL`, `ASCII_RAMP` | tamanho dos caracteres e a escala de brilho do filtro |
| `UPGRADES` | os upgrades oferecidos ao subir de nível |

Os sorteios de cada tipo de pedaço (quantas árvores, chance de cemitério) ficam em `chunkProps`, e os círculos de colisão de cada objeto em `COLLIDERS`.

## Limitações conhecidas

- Precisa de internet na primeira carga (Three.js e bitECS via CDN).
- Os tiros atravessam o cenário; só herói e inimigos colidem com ele.
- O cache de colisores do cenário é limpo por inteiro quando passa de 500 pedaços (simples e suficiente; os pedaços próximos são recalculados na hora).
