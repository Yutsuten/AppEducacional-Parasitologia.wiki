Esta classe permite a criação de um botão no jogo.

Para instanciar um botão, basta usar a seguinte sintaxe:

```javascript
variavel = new Game.Button("botaoNormal.png", "botaoHover.png", "botaoClicado.png", "texto do botao", style);
```

Sendo que os 3 primeiros parâmetros são imagens para os 3 diferentes estados do botão.
É escolhido no quarto parâmetro qual o texto a ser mostrado no botão,
e o último parâmetro é escolhido o estilo do texto do botão.

## Métodos
### setPosition(coordX, coordY)
Posiciona o botão na coordenada desejada.

### setAlpha(newAlpha)
Altera a transparência do botão.
Botão opaco tem alpha = 1,
enquanto botão totalmente transparente tem alpha = 0.

### setZorder(newZorder)
Altera a ordem com que o botão será desenhado.
Por padrão, z-order tem valor 5.
