A classe Line é a classe que permite desenhar linhas na cena.
Esta classe herda todas as caracteristicas da classe Primitive.

Para desenhar uma linha, basta usar a seguinte sintaxe:

```javascript
variavel = new Game.Line(x1, y1, x2, y2, lineWidth);
```

Sendo que x1 e y1 são as coordenadas do início da linha,
e x2 e y2 as coordenadas do fim da linha.
Ao ligar as duas coordenadas,
a biblioteca o faz com uma linha de largura *lineWidth* pixels.

## Métodos
Dois métodos herdados de Primitive foram desabilitados:
- setPosition
- setRotation

Além disso, outros 2 métodos foram implementados nesta classe:

### addArrowAtBeginning(size)
Adiciona uma marca (triângulo) que representa uma seta no início da reta.

Caso o parâmetro *size* (opcional) não seja colocado,
o tamanho do triângulo será 7 vezes a largura da linha.

### addArrowAtEnd(size)
Adiciona uma marca (triângulo) que representa uma seta no fim da reta.

Caso o parâmetro *size* (opcional) não seja colocado,
o tamanho do triângulo será 7 vezes a largura da linha.
