## Sobre o protótipo
O protótipo é uma aplicação informativa feita com o Flutter sobre o jogo Tapper. Na aplicação terão:
* Imagens do jogo com seus cenários e personagens variados;
* Informações sobre o jogo, como sinopse e descrição completa;
* Informações da gameplay, como mecânicas e controles. 

A seguir vão ter imagens do protótipo junto da explicação dos widgets da aplicação Flutter que serão utilizados.

## Telas do protótipo
![Telas do protótipo do aplicativo](https://github.com/yuritelis/PrototipoMobile/blob/main/img/telas%20do%20app.png)

### Explicação
1 - AppBar <br>
O AppBar é o widget usado para a mudança de telas e existe em todas as telas do protótipo. Nele estão o Menu, que é utilizado para navegar pelas telas (apenas na tela inicial do app), uma seta para retornar a tela inicial (nas telas de informações do jogo, gameplay e imagens do jogo) e o título da tela.
<br>
2 - Text <br>
O widget Text é usado para explicar sobre o jogo, as imagens e etc.
<br>
3 - Image <br>
O Image é o widget usado para as imagens do jogo.

## Mapa de navegação
![Caminho das telas do protótipo do aplicativo](https://github.com/yuritelis/PrototipoMobile/blob/main/img/caminho%20das%20telas.png)

### Explicação
1 - Tela inicial <br>
A tela inicial do aplicativo conta com a sinopse de Tapper e a foto da capa do jogo. Nesta tela tem o widget AppBar com o Menu e um Text com o título da tela, um widget Image e um widget Text.
<br>
2 - Sobre o jogo <br>
A tela possui um widget AppBar com um ícone de voltar para a tela inicial e um Text com o título da tela, um widget Image com captura de tela do jogo e um widget Text com as informações sobre o jogo, como personagens, fases e etc.
<br>
3 - Gameplay <br>
A tela de gameplay possui um widget AppBar com um ícone de voltar para a tela inicial e um Text com o título da tela, um widget Image com captura de tela do jogo e um widget Text com os controles e descrição de como funciona a gameplay do jogo.
<br>
4 - Imagens do jogo <br>
A tela de imagens do jogo conta com capturas de tela do jogo. Esta tela possui um widget AppBar com um ícone de voltar para a tela inicial e um Text com o título da tela, um widget Image com captura de tela do jogo e um widget Text descrevendo cada Image.