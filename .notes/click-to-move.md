# Clicar no chão para andar: decisões do planejamento

Sessão de /grilling iniciada em 2026-11-27. Este arquivo vive só na branch `notes/click-to-move` do fork, que nunca entra no PR. Ao tomar novas decisões, atualize aqui, faça commit e push.

- Fork: https://github.com/J3anSimas/lofi-lobby (`origin`); original: `upstream` (YudiG12/lofi-lobby)
- Antes de começar: `git fetch upstream && git checkout -b feat/click-to-move upstream/main`
- PR relacionado aberto: #78 (zoom com a rodinha do mouse, euvitor), que mexe na mesma área de entrada do mouse

## Como retomar em outro computador

```sh
git clone https://github.com/J3anSimas/lofi-lobby.git
cd lofi-lobby
git remote add upstream https://github.com/YudiG12/lofi-lobby.git
git fetch origin notes/click-to-move
git show origin/notes/click-to-move:.notes/click-to-move.md   # ler sem sair da main (no Git Bash: prefixe com MSYS_NO_PATHCONV=1)
```

Depois, peça ao Claude Code: "leia `.notes/click-to-move.md` da branch `origin/notes/click-to-move` e continue o /grilling do clicar para andar a partir da pergunta 5".

A branch `notes/click-to-move` guarda só este arquivo. Ela não vai para o PR: o PR sai de `feat/click-to-move`, criada a partir de `upstream/main`.

## Fatos do código (src/main.js, commit b51ecaf)

- `loop()` (~l. 4554) monta `dx/dz` a partir de `keys` e do joystick de toque (`stick`), e depois move eixo por eixo com `isFree()`, deslizando nas paredes. `SPEED = 9`, Shift multiplica por 1,5.
- Joystick de toque: `canvasEl.addEventListener("pointerdown")` (~l. 2766) ignora o que não é `pointerType === "touch"`. O mouse no canvas hoje não faz nada.
- Câmera fixa: `pos + (0, 38, 42)`, olhando para o jogador, sem rotação.
- Nomes acima dos trainers são `div`s HTML (`nameTag`, ~l. 3907). Um clique neles não chega ao canvas, então não há conflito.
- `isFree(x, z, currentY)` (~l. 2351): limites da cidade, `solidBoxes`, `onRide`, lago (`inPond`), **capivara (único obstáculo móvel)**, mural, postes e altura/água em 5 pontos do corpo (`topHeight`, `isWater`, `MAX_STEP = 1,2`). Faz até cerca de 10 raycasts por chamada.
- Cidade com cerca de 100 × 100 unidades, `BODY_RADIUS = 0,9`.
- Interações (`eAction`, ~l. 4451) são por proximidade mais a tecla E. Não existe objeto 3D clicável.
- Rede: o cliente envia a própria posição (`sendPosition`). O servidor não muda.
- Não há suíte de testes no `package.json` (scripts: dev, dev:server, build, deploy). O teste é manual no navegador, em duas abas.
- Próximo ADR livre: `docs/adr/016-...`, que precisa entrar na tabela Architecture do README em ordem.

## Decisões tomadas

1. **Escopo:** só clicar no chão para andar até o ponto. Clicar em objetos para interagir fica para um PR seguinte, reaproveitando o "andar até um ponto".
2. **Como chega lá:** pathfinding (A* numa grade), não linha reta.
3. **Grade:** calculada sob demanda com cache. O A* testa cada vizinho só quando chega nele, usando a mesma regra de colisão das teclas, e guarda o resultado. Há um limite de quadrados explorados por clique para não travar o frame.
4. **Capivara e obstáculos móveis:** o planejamento e o cache usam só os obstáculos fixos (é preciso separar no `isFree()` a checagem fixa da checagem da capivara). Durante o trajeto vale o `isFree()` completo. Se o trainer ficar cerca de 0,5 s sem avançar, recalcula uma vez a partir de onde está. Se continuar preso, para.

## Em aberto: pergunta 5 (onde parei)

Clique num lugar onde não dá para ficar (telhado, lago, poste, fora da cidade):
- **A (recomendada).** Vai para o quadrado caminhável mais próximo do clique, num raio de cerca de 4 unidades. Fora disso, ignora o clique. Clicar no lago leva à margem.
- B. Ignora o clique.
- C. O A* vai até o quadrado explorado mais perto do alvo, sem limite de raio.
- Detalhe proposto: o raycast acerta a malha da cidade. Se cair num telhado, o alvo passa a ser o chão abaixo (`groundHeight()`).

## Ainda a perguntar (rascunho da ordem)

- Feedback visual: marcador no chão no destino? Cursor diferente sobre o chão?
- Cancelamento: tecla de movimento cancela? Novo clique substitui o trajeto? Esc cancela?
- Correr: Shift no momento do clique, Shift segurado durante o trajeto, ou duplo clique?
- Segurar o botão e arrastar: recalcula continuamente ou só o clique conta?
- Botão: só o esquerdo? Diferenciar clique de arrasto (limiar em pixels)?
- Toque no celular: um toque rápido também anda até o ponto, ou o toque continua só no joystick?
- Estados: sentado (clique levanta?), em brinquedo (ignora), mural aberto ou jogo pausado (ignora), pescando (andar recolhe a linha, como já acontece com as teclas?).
- Direção do sprite (4 direções) em trajeto diagonal, e suavização do caminho da grade (evitar zigue-zague).
- Tamanho do quadrado da grade (1 unidade?) e limite de quadrados explorados.
- Onde fica o código: módulo novo `src/click-to-move.js` (como `stones.js`, `fishing.js`) com interface pequena, recebendo `isFree` estático por injeção.
- Documentação: ADR 016, linha nova na tabela de controles do README e entrada no CHANGELOG.
- Roteiro de teste manual em duas abas.
