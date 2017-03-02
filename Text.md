Esta classe permite escrever textos na tela do jogo.
Por padrão, o pivo do texto está no canto superior esquerdo do texto.

Para escrever um texto, basta usar a seguinte sintaxe:

```javascript
variavel = new Game.Text("texto a ser escrito", style);
```

O estilo do texto pode ser escrito na seguinte forma:

```javascript
{
  "default": {fontFamily: "Arial", fontSize: "30px",
    dropShadow: true, dropShadowBlur: 10,
    fill: 0xFFFFFF, align: "left"
  },
  "i" : {
    fontStyle: "italic"
  },
  "b" : {
    fontStyle: "bold"
  }
}
```

Não é obrigatório colocar todos os parâmetros como no exemplo acima.
É suficiente colocar a fonte e a cor (*font* e *fill*).

*Fill* é a cor do texto representada em hexadecimal.

## Métodos
### setPosition(coordX, coordY)
Posiciona o texto na coordenada desejada.

### setAlpha(newAlpha)
Altera a transparência do texto.
Texto opaco tem alpha = 1,
enquanto texto totalmente transparente tem alpha = 0.

### setRotation(newRotation)
Rotaciona o texto.
A rotação é dada é graus no sentido horário.

### setAnchor(anchorX, anchorY)
Altera o pivo do texto.
São usados valores entre 0 e 1,
sendo que 0;0 é o canto superior esquerdo da imagem.

Por padrão, o pivo do texto é 0;0.

### changeAlpha(newAlpha, time)
Altera o valor de alpha (transparência) do texto para um novo alpha (newAlpha),
sendo que esta alteração irá acontecer durante o tempo determinado em *time* (milissegundos).

### enable()
Habilita o texto e permite que ele fique visível ao usuário.

### disable()
Desabilita o texto, como se ele não existisse mais.
