# Cada conceito usado no jogo como mecânica:  
### Interação teclado/mouse:  
  
1. W/A/S/D no teclado serve para a movimentação do personagem. O espaço, é responsável pelo pulo do personagem.  
2. O movimento do mouse é responsável pela movimentação da camera. O botão direito usa o ataque básico do personagem, e o botão esquerdo atira a teia nos prédios e inimigos
  
### Colisões:  
  
1. Colisão no personagem, é usada para interagir fisicamente com o mapa e principalmente é usado para que os inimigos consigam tirar vida do jogador  
2. Colisão nos inimigos faz a mesma coisa que as colisões com o jogador, além de ser usado um colisor com trigger para criar o raio de visão dos inimigos  
3. A principal utilidade dos colisores é com a mecânica de teia, as colisões são usadas com o raycast para fazer as teias funcionarem e o jogador se prender 
  
### Física:  
A física é criada através de rigidbody nos objetos que devem ter física, como player e inimigos. o rigidbody é usado para mecanicas importantes no jogo, como a movimentação básica do jogador e inimigos, o pulo do jogador, e a mecânica mais importante do jogo: as teias, o rigidbody permite adicionar fisica e faz possivel o jogador se balançar nas teias
  
### Junções:  
No jogo as joints foram usadas exclusivamente para fazer a mecânica de teias, juntamente com os raycast, as joints compõem a física da teia em si, com uma spring joint no objeto acertado e uma na mão do personagem é possível criar o efeito parecido com o das teias do homem-aranha.
  
### Raycast:  
Com o botão direito o raycast é lançado, se ele atingir um prédio ou um inimigo, ele pega as informações do lugar acertado (posição no mundo) e do objeto acertado, e cria uma joint com a posição especifica do lugar acertado, e no mesmo código o gameObject da mão do jogador, onde outra joint também é criada, e elas são conectadas para que uma puxe a outra, a forma como puxam depende do que o jogador acertou, se o jogador acertou um prédio ele será puxado, porém se ele acertar um inimigo o jogador irá puxar ele.
  
### Iluminação:  
A fonte de iluminação usada foi a própria directional light, a luz inicial que aparece quando você cria um projeto da unity, ela foi redirecionada e algumas alterações foram feitas na temperatura, cor e intensidade da luz para dar a impressão de um inicio de uma noite clara, servindo de ambientação   
  
### Orientação a objeto:  
A orientação a objeto foi o que permitiu fazer diferentes tipos de inimigos usando códigos parecidos ou o mesmo código para situações diferentes, como o código de atacar que é praticamente o mesmo em todas as entidades do jogo, além de fazer a herança de atributos que também foi usada nas mecânicas do jogo  
  

