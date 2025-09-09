<h2>Fase 2: Cozinha<h2>
<h3>Dupla</h3>
<p>Sabrina Caetano: programação</p>
<p>Vitória Colussi: Parte visual</p>
<h3>Descrição da fase</h3>
<p>A segunda fase do jogo se passa na cozinha criada na Unity. O jogador precisa pegar as poções ao logo da cozinha e colocá-las na panela para fazer uma poção. Essa fase é inspirada no filme Estômago (2007), fazendo referência às cozinhas utilizadas pelo protagonista ao longo da narrativa.</p>
<h3>Link da cena</h3>
[CenaCozinha](https://drive.google.com/file/d/1LedYR0rTytd0pWVbHzwBq5ucLzTEhzPn/view?usp=drive_link)

### Imagens da Fase
<img width="600"  src="https://github.com/user-attachments/assets/47902fa5-c26c-42fb-adc1-93aad7037703" />
<img width="600"  src="https://github.com/user-attachments/assets/e4320a69-df89-4c2c-83cb-55a106d1e52d" />
<img width="600"  src="https://github.com/user-attachments/assets/fda5b102-e7cd-4860-92ef-b8f68ef6e10b" />

### Mecânicas
<p>Na cena, ao se aproximar das poções,o jogador deve apertar a tecla "E" para pegar o objeto,que aparece em sua mão. Em seguida ele deve levar o objeto à panela e apertar a mesma tecla para depositar a poção na mesma.</p>

### Programação
<p>Para a programação dos dois scripts presentes no jogo, foi utilizado o mesmo conceito,porém invertidos</p>

## Para pegar os Objetos
<p>Para pegar as poções,os objetos receberam o script e foram conectadas ao Gameobject identico na mão do jogador. Assim, quando o jogador entrasse em contato com a poção e apertasse na tecla,a que estava na cena é desativada e a que está na mão do jogador é ativada.</p>

<img width="600"  src="https://github.com/user-attachments/assets/2c516e9d-4a49-4616-b845-f083c9ef5589" />

## Para colocá-los na Panela
<p>Para colocar os objetos na panela,o jogador precisa chegar perto dela e apertar a tecla "E", assim,o script na panela pode identificar qual das poções foi colocada lá e desativar a mesma da mão do jogador. Essa lógica será utilizada junto a uma lista e quando o jogador colocar todas as poções na panela parecerá o tabuleiro que leva o jogador para a proxima fase do jogo</p>
<img width="600"  src="https://github.com/user-attachments/assets/6b3cbeb9-00eb-4948-92c5-3f03d9e545b8" />

## A panela
<p>A panela foi modelada na aplicação Blender e foi customizada com um Material criado no proprio Unity</p>
<img width="600"  src="https://github.com/user-attachments/assets/aa0d782a-4235-436d-b555-83fd139ee407" />

