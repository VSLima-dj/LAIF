# LAIF

Um jogo 2D desenvolvido com **Phaser 3.11.0**, utilizando uma perspectiva top-down e estética inspirada em jogos como *Undertale* e *Deltarune*.

O jogador pode explorar diferentes cenários, conversar com personagens, escolher respostas e descobrir elementos da história por meio das interações.

DESENVOLVEDORES:

JOÃO VITOR ROCHA
LUCAS GABRIEL PONTES
IVAN MENDES DA COSTA

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript
- Phaser 3.11.0
- Pixel Art

## Como executar

1. Baixe ou clone o projeto.
2. Abra a pasta no Visual Studio Code.
3. Execute o arquivo HTML utilizando uma extensão de servidor local, como o Live Server.
4. Abra o endereço disponibilizado no navegador.

## Controles

| Tecla | Ação |
|---|---|
| ↑ | Movimentar para cima |
| ↓ | Movimentar para baixo |
| ← | Movimentar para a esquerda |
| → | Movimentar para a direita |
| Z | Interagir com personagens próximos e avançar diálogos |

## Cenários

O jogo possui cinco cenários implementados:

- **Pátio:** cenário inicial, onde o jogador encontra Nubert.
- **Corredor:** área de circulação que conecta diferentes ambientes.
- **Pátio 2:** cenário com o cozinheiro Nubert.
- **Pátio 3:** cenário onde o jogador encontra Alerten.
- **Corredor 2:** cenário onde o jogador encontra Carder.

As transições entre os ambientes acontecem ao entrar em zonas específicas do mapa. O jogo utiliza efeitos de desaparecimento e reaparecimento (*fade*) para tornar a mudança de cenário mais suave.

## Interações com personagens

As interações são realizadas pressionando **Z** quando o jogador está próximo de um personagem.

Durante os diálogos, a movimentação do jogador fica temporariamente bloqueada.

### Nubert — Pátio

- Possui diálogos apresentados com efeito de digitação.
- Apresenta um retrato durante a conversa.
- Permite inserir o nome do jogador, com limite de 14 caracteres.
- Possui respostas diferentes dependendo das escolhas realizadas.
- Algumas falas utilizam o nome informado pelo jogador.

### Cozinheiro Nubert — Pátio 2

- Possui um diálogo relacionado à escolha de lanches.
- Apresenta cinco opções de lanche.
- As opções atualmente levam ao mesmo conjunto de falas.

### Alerten — Pátio 3

- Possui diferentes expressões representadas por frames de uma spritesheet.
- Suas expressões mudam conforme as chamadas de `tocarAlerten()`.
- Apresenta opções de diálogo para o jogador.
- Utiliza uma janela de alerta (`alert()`) em uma parte da interação.

### Carder — Corredor 2

- Possui diálogos próprios.
- Apresenta duas opções de resposta.
- Utiliza pausas programadas em determinadas falas, por meio da marcação `{pausa:1200}`.

## Sistemas implementados

### Movimentação

O personagem pode se movimentar nas quatro direções utilizando as setas do teclado.

A velocidade de movimentação está configurada em `160`.

### Animações

O personagem possui animações direcionais para caminhar e animações de repouso (*idle*).

As animações são controladas de acordo com a direção do movimento.

### Câmera

A câmera acompanha o jogador durante a exploração dos cenários.

Cada cenário possui seus próprios limites de câmera, evitando que a visualização ultrapasse as dimensões do mapa.

### Colisões

O jogo utiliza áreas de colisão para impedir que o personagem atravesse determinados elementos do cenário.

Também existem zonas invisíveis utilizadas para identificar a entrada e a saída de ambientes.

### Interação com árvores

Uma das mecânicas visuais consiste em alterar a transparência de determinadas árvores quando o jogador se aproxima, permitindo visualizar o personagem que estaria escondido atrás delas.

### Sistema de diálogos

O sistema de diálogos possui:

- Exibição gradual das letras.
- Continuação das falas utilizando a tecla Z.
- Opções de respostas.
- Funções de callback para executar ações após determinadas falas.
- Pausas programadas entre trechos de texto.
- Bloqueio temporário da movimentação durante conversas.

### Transição entre cenários

As transições utilizam:

- Zonas de detecção.
- Coordenadas de entrada e retorno.
- Efeito de fade.
- Tempo de espera para evitar ativações consecutivas.
- Atualização dos limites da câmera e do cenário.

## Organização do código

O projeto está organizado em um arquivo HTML que contém a estrutura da página, os estilos e o código JavaScript responsável pelo funcionamento do jogo.

Entre as principais partes da implementação estão:

| Estrutura | Responsabilidade |
|---|---|
| `preload()` | Carregamento de imagens e spritesheets. |
| `create()` | Criação dos elementos, animações e configurações iniciais. |
| `update()` | Atualização contínua da movimentação e dos sistemas do jogo. |
| `falar()` | Exibição e controle dos diálogos. |
| `perguntar()` | Apresentação das opções de resposta. |
| `tocarAlerten()` | Alteração da animação de Alerten. |
| `limparCenario()` | Remoção dos elementos do cenário anterior. |
| `atualizarLimites()` | Atualização dos limites do cenário e da câmera. |

## Assets

As imagens utilizadas pelo jogo ficam armazenadas na pasta `assets`, organizadas de acordo com os cenários e personagens.

Os arquivos incluem:

- Mapas e camadas dos cenários.
- Spritesheets dos personagens.
- Imagens de objetos e elementos decorativos.
- Retratos utilizados nos diálogos.

## Observações

O projeto está em desenvolvimento. Algumas interações possuem comportamentos provisórios e podem receber novas respostas, animações e funcionalidades conforme o desenvolvimento da história.

---

**Projeto:** LIFE — Jogo  
**Engine:** Phaser 3.11.0  
**Linguagem:** JavaScript  
**Formato:** Jogo 2D para navegador

Partindo desse mesmo princípio, vamos começar com nubert:

ele falará primeiro, em vez de oi jojo "bem vindo ao laif, um projeto de muito baixo orçamento criado por João, Ivan e Lucas!" ai a caixa reseta e ele pergunta, e seu nome? qual é? ai o jogador poderá digitar o nome dele. e para alguns nomes, separei algumas reações especiais:

Glauber: seja bem vindo meu professor, espero que goste!

Elinelson: meu filho, esse jogo tem nota que começa com Z, e num é uns zoito não.

João, Lucas ou Ivan (caso for um desses 3): eu sei quem são, me criaram.

Styven: todo mundo ama o styven, inclusive eu

Alana: EXcelente nome, tendeu EX celente!!!, ai mostra o sprite de 128x 128 do nubertDial.png, na pasta assets, por 128 x 128, mostra o primeiro sprite do lado esquerdo da caixa de mensagens, nisso, a letra da uma afastada para a direita.
depois, mostra outra caixa de dialogo: não teve graça né  com a segunda imagem do sprite, e depois "..." com a terceira imagem, e ai esses sprites somem.

Milena: depois dessa aula ela vai pedir um cuca pop

Analuiza: depois dessa aula ela vai querer ir para casa

EnzoGabriel/Biel ou Rafinha/LucasRafael: Ai ta certo Major 😎👍

Mari/Mariana: a página web atualiza sozinha e o jogo começa tudo denovo

para os demais nomes: Uau, mais criativo que você só Van Gogh

e pronto.

Depois desse dialogo do nome, o jogador poderá interagir com ele denovo e apartir dai, ele poderá citar seu nome novamente.

Então, acredito que você tenha algumas duvidas desse jogo, então vamos começar respondendo elas. Ai mostra três opções

a. por onde devo começar?
b. quem é você
c. que horas o joão foi dormir terminando isso?

a. comece coletando o dinheiro espalhado pelo mapa
ai essa pergunta gerará mais duas: entendi - que dinheiro? to vendo nenhum

ai se o jogador responder: entendi: ai o dialogo se encerra, se ele responder a segunda opção, ai fará o mesmo sistema de aparecimento de sprites, mas agora usará o NubertRock.png 128x128 e dirá: verdade, ai você tem que falar com a Rosa para pagar nosso auxilio e bolsa! ai o dialogo se encerra.

b. ele dirá: sou nubert, com o mesmo sistema de sprites, mas mostrando o nubertBase.png 128x128 seu assistente nesse jogo de baixo orçamento, incompleto, inicial, sem investimento e que tirou noite de sono! e o dialogo se encerra. 

c. ele mostrará "..." com o sprite NubertNervoso.png 128x128 e pronto, o dialogo se encerrará.


agora o alerten: o jogador interagirá com ele e ele mostrará um alert: "ola [nome que o jogador escolheu], eu sou o alerten, e ai aparecerá a caixa de dialogo e terá duas opções: a. por que você se chama alerten? e a b. você nem é estudante do ifal

caso o jogador queira a, ele falará: bem, me chamo alerten por que eu falo em grego (mostrará o segundo frame dele) ai depois que o jogador aprtar ok no alert, ele mandará outro alert: É CLARO QUE ME CHAMO ALERTEN POR QUE EU MANDO MENSAGEM EM ALERT! É QUE NEM PERGUNTAR PARA UMA COLHER DE CHÁ POR QUE ELA SE CHAMA COLHER DE CHÁ!, ai mostrará o terceiro frame do alerten, e ai o dialogo se encerra.

o jogador queira b. ai ele mostrará o quarto sprite e dirá em alert: é claro que eu sou, e ai o sprite dele muda para o quinto, e vale lembrar que a proporção do alerten.png é de 200 x 128

INTERAÇÃO EXTRA: quadro de avisos do lado da porta no corredor1


