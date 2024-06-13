### Sobre o jogo mandatório 2D Pong

Para que o jogo funcione com sucesso em uma página HTML, é necessário importar estas duas linhas no `<head>` da página HTML:

```
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">

<script src="https://cdnjs.cloudflare.com/ajax/libs/fontfaceobserver/2.1.0/fontfaceobserver.standalone.js"></script>
```

O primeiro link importa a fonte "Press Start 2P" utilizada no placar e na contagem regressiva. Esta fonte foi inspirada nas fontes dos jogos da Namco dos anos 80 e serve muito bem ao nosso propósito de releitura de um jogo clássico.

O segundo link importa um script no qual permite somente que o jogo seja renderizado após a fonte "Press Start 2P" ser importada e carregada com sucesso.

#### Sobre as variáveis de configuração do jogo

Do estado atual de como o jogo foi implementado, existem diversas variáveis passíveis de personalização da experiência do jogo. É possível alterar o plano de fundo do ping pong, mudar a cor da palheta, da bolinha, das linhas e da rede do jogo. Assim como alterar a cor do placar (scoreboard) e a dificuldade do jogo contra a IA. Esta última definida em `AI_DIFFICULT`.

O jogador pode também escolher a modalidade do jogo: `single` ou `local` em `GAME_MODE`. Estes modos significam respectivamente um jogo contra a IA ou um jogo local contra outro jogador, ambos utilizando o mesmo teclado.

Todas estas variáveis, bem como algumas outras não mencionadas estão na variável `const SETTINGS`.

#### Sobre a implementação do jogo

As funções e arquivos do jogo são os seguintes: um `index.html` para renderizar o jogo e um `pong.js` com a lógica do jogo em si. Por sua vez, a arquitetura do jogo é a seguinte:

- `main()`
	- Esta função inicializa o jogo configurando um canvas com as dimensões especificadas em `SETTINGS` e cria uma instância da classe `Game` para receber o jogo neste canvas.
- `class Game`
	- A classe mais importante deste projeto uma vez que ela é responsável por chamar a classe `Render` para desenhar o jogo, instanciar os jogadores e a bolinha, assim como gerenciar o estado da partida, desde a verificação de colisões até a velocidade gradual crescente da bolinha ao longo da partida.
- `class Render`
	- Esta classe é responsável por desenhar todos os elementos gráficos do jogo: a contagem regressiva, o placar com a fonte personalizada, as palhetas dos jogadores, a rede (_net_) no meio do canvas e a bolinha.
- `class Player`
	- Esta classe implementa a movimentação do jogador no jogo através da instância da classe `KeyHander`. Se o modo de jogo for `single`, o jogador 1 pode mover a palheta usando W ou D, assim como as setas de cima e de baixo (_arrow up e arrow down_). Se o modo de jogo for `local`, então o jogador 1 move-se com W e D e o jogador 2, com as setas de cima e de baixo.
- `class AI extends Player`
	- Esta classe **estende** (_extends_) a classe `Player` e implementa o algoritmo de inteligência artificial para jogar contra um jogador humano. A solução escolhida foi o algoritmo de Kalman.
- `class Matrix`
	- Uma classe auxiliar abstrata com constantes e métodos estáticos. A classe `AI` faz uso da classe `Matrix` para realizar os cálculos preditivos de movimentação da bolinha através de várias operações matemáticas com matrizes.
- `class Ball`
	- Esta classe implementa a bolinha do jogo.
- `class KeyHandler`
	- Esta classe é responsável por monitorar as teclas pressionadas pelo jogador e responder somente quando as teclas observadas são acionadas. Da maneira como foi implementada, esta classe é responsável pela fluidez e responsividade da mecânica de jogo.

### Considerações sobre o algoritmo da IA

Visto que a IA só pode "olhar" o estado do jogo uma vez por segundo, ela deve ser capaz de prever a trajetória da bolinha. Entretanto, dado a dinâmica veloz da partida, faz-se necessário a realização de muitas simulações ou o uso de um algoritmo extremamente rebuscado para prever **com precisão adequada** o deslocamento da bola, além de considerar as colisões nas bordas e na palheta adversária.

Dito isso, o **algoritmo A* ou A-star** seria o mais indicado por sua eficiência. otimização e completude. Porém, o módulo baniu o uso desde algoritmo de grafos.

Outras opções que fazem o uso de grafos são o aprendizado por repetição ou redes neurais, que permitiriam treinar uma AI para identificar padrões de jogo e responder de acordo com o contexto.

No fim, três opções interessantes para o nosso problema seriam:
	- Regressão linear preditiva
	- Filtro de Kalmar
	- Simulação de Monte Carlo

Durante o processo de desenvolvimento, para a restrição de 1 segundo imposta pelo módulo, o algoritmo de Monte Carlo era o que obteve qualitativamente o melhor desempenho na experiência de jogo. O ponto negativo é o alto consumo de recursos, sendo preciso utilizar 10 mil simulações e dois laços aninhados (_nested loops_) `for` para o tempo de simulação e a contagem total de simulações, o que por vezes resultava em alguns pequenos travamentos durante a partida.

A outra opção, mais fácil de implementar que utilizando uma regressão linear, era o algoritmo de Kalman. A solução consiste no uso de matrizes para criar uma série de observações e medições ao longo do tempo para criar estimativas de variáveis imprevistas. No nosso caso, a trajetória da bolinha.

O modo fácil segue a restrição do módulo no qual a IA vê o jogo a cada um segundo. Nos modos médio, difícil e lendário, a IA checa com mais frequência o estado da partida para ser capaz de oferecer previsões mais precisas sem com isso gastar muitos recursos computacionais como no caso do algoritmo de Monte Carlo.
