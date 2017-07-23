# Introdução

Este repositório é o projeto final da Disciplina de Computação Gráfica, do curso BCC-So 2017/1, da UFSCar Sorocaba. Desenvolvido pelos alunos Eduardo Rodrigues da Cruz, Gabriel Piovani e João Francisco de Paula.

![](https://github.com/EduardoCruzx/projetoCG/blob/master/img/Exec/game.png)

### Tema e Objetivos:

Como tema, pensamos em fazer algo como uma mistura da série de filmes Indiana Jones com a série de jogos Tomb Raider. Tivemos a ideia de criar uma cena como se fosse de um videogame com uma caverna ou tumba de pedra com um tesouro, algum inimigo, e uma câmera simulando o personagem jogável deste game.

Definimos como objetivos: a criação de uma salão quadrado, representando a caverna; disposição de quatro estátuas de ouro, para preencher a caverna; um diamante como tesouro, em cima de uma caixa ou baú; meios para que o usuário possa controlar o seu personagem; uma música de trilha sonora para o jogo; um inimigo sobrenatural, no caso um esqueleto, com um layout mesclando Minecraft e Lego. 
 
Bônus: Na fase final pensamos em utilizar chamas para decorar o ambiente.

### Funcionalidades:

A funcionalidade principal é a de controlar o seu personagem. Sendo um jogo em primeira pessoa, ao movimentar a câmera, o usuário movimenta o personagem.
Por meio do teclado, o jogador pode realizar essa movimentação. Movendo o mouse, o jogador pode escolher pra onde olhar na caverna, e auxiliar sua movimentação, enquanto anda.

Uma segunda funcionalidade é a troca de câmeras, em que o jogador pode definir quais das três câmeras disponíveis utilizar (sendo uma para a sua movimentação, e as outras duas apenas para visualização da cena).

A terceira funcionalidade é a música ambiente, trilha sonora do jogo: a música tema principal dos filmes Indiana Jones.


# Desenvolvimento do Projeto

### Implementação geral e Bibliotecas:

No geral, o projeto foi desenvolvido utilizando WebGL, com o auxílio da biblioteca THREE, do site [threejs.org](http://threejs.org), mas buscando utilizar sempre os conceitos aprendidos em sala de aula. 

Também utilizamos:  

Uma biblioteca especializada para as [chamas](https://github.com/yomotsu/VolumetricFire).  
A ideia geral do [exemplo](https://threejs.org/examples/#misc_controls_pointerlock) de controle do Threejs, para a movimentação do personagem.

### Divisão de Tarefas:

A teoria, o tema e os métodos a serem implementados em cada fase, foram discutidos informalmente entre os membros do grupo através de conversas pessoais e discussões em grupo de mensagens no Facebook criado para o projeto. 

Durante as 5 fases iniciais, todos os membros desenvolveram igualmente as funcionalidades requisitadas. Na fase final, como o aluno Eduardo possuía uma maior facilidade com JavaScript, ele ficou a frente da implementação, com auxílio dos outros dois membros.

### Dificuldades Encontradas:

As nossas maiores dificuldades foram em aprender o funcionamento e a utilização da biblioteca WebGl e no fim conseguir criar um projeto coeso, que fosse plausível. Uma segunda dificuldade esteve em abstrair os conceitos passados em aula e passá-los para a lógica especificada em cada fase.

Durante todo o semestre, a cada funcionalidade e conceito aprendido, mudamos as nossas ideias iniciais, adicionando novas ideias e excluindo ou aprimorando ideias mais complexas ou desnecessárias.


# Manual de utilização

### Arquivo:

O projeto foi desenvolvido para ser multiplataforma. Para executa-lo, basta ter um browser e abrir o arquivo [index.html](https://github.com/EduardoCruzx/projetoCG/blob/master/index.html), na pasta raíz do repositório. 

Como a aplicação carrega arquivos externos (os objetos, texturas, etc), dependendo das restrições de segurança do navegador, ele pode impedir que a aplicação seja executada. A melhor solução é rodar um servidor local na pasta do projeto, e acessar o arquivo pelo servidor. Uma outra solução (menos segura) é alterar as configurações de segurança do seu navegador. 

### Gameplay:

![](https://github.com/EduardoCruzx/projetoCG/blob/master/img/Exec/main.png)

- Use as teclas W-A-S-D para movimentar-se pela caverna.
- Pressione a tecla ESPAÇO para pular. 
- Mova o mouse para movimentar a visão do personagem e orientar o seu deslocamento pela caverna.
- Clique com o botão (esquerdo ou direito) do mouse para trocar de câmera.


# Requisitos atendidos:

### Básicos:

#### Objetos carregados de arquivos:

Utilizamos dois objetos carregados de arquivos. 

Um objeto na forma de um homem:  

![](https://github.com/EduardoCruzx/projetoCG/blob/master/img/Exec/homem.png)

E outro na forma de uma mulher:  

![](https://github.com/EduardoCruzx/projetoCG/blob/master/img/Exec/mulher.png)

Ambos para serem utilizados como representantes das estátuas de ouro, após a aplicação de texturas.

#### Formas simples

Utilizamos diversas formas simples. Cubo (a caixa embaixo do diamante), octaedro (o diamante), paralelepipedos (as paredes, o teto e o chão. Todos com texturas.  

![](https://github.com/EduardoCruzx/projetoCG/blob/master/img/Exec/diamond.png)

