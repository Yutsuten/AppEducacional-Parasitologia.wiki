Imagens por padrão tem seu pivo no centro da imagem
(posicionar uma imagem na origem 0;0, por exemplo, deixará seu centro naquela posição),
e não são interativas.

Para instanciar uma imagem, basta usar a seguinte sintaxe:

```javascript
variável = new Game.Image("nomeDaImagem.png")
```

As imagens podem ter o formato png ou jpg.

## Métodos
### setPosition(coordX, coordY)
Posiciona a imagem na coordenada desejada.

O canvas do qual as imagens podem ser desenhadas tem o tamanho de 1920x1080.

### setScale(newScale)
Altera a escala da imagem para o valor desejado.
O padrão é 1.

Escala 2 é o dobro do tamanho
e escala 0.5 é a metade do tamanho.

### setAlpha(newAlpha)
Altera a transparência da imagem.
Imagem opaca tem alpha = 1,
enquanto imagem totalmente transparente tem alpha = 0.

### setZorder(newZorder)
Altera a ordem com que a imagem será desenhada.
Por padrão, z-order tem valor 5.

Imagens com z-order maior serão desenhados primeiro,
enquanto imagens com z-order menor serão desenhados depois.
O que é desenhado depois pode encobrir desenhos que foram desenhados antes.

A comparação é com a distância do observador.
Quanto mais próximo (valor menor),
menor a chance daquele objeto ser encoberto.

Por padrão o background tem z-order de valor infinito,
afinal todo o resto fica na frente dele.

### setTint(red, green, blue)
Permite filtrar a imagem em relação a uma cor.
As cores do RGB podem variar de 0 a 255.

### setBrightness(newBrightness)
Altera o brilho da imagem.

Brilho de 255 deixa a imagem com as cores normais,
enquanto brilho 0 deixa a imagem completamente escura.

### setRotation(newRotation)
Rotaciona a imagem em relação a seu pivo.

A rotação é dada é graus no sentido horário.

### setHeight(newHeight)
Altera a altura da imagem em pixels,
ajustando a largura automaticamente para manter a escala.

### setWidth(newWidth)
Altera a largura da imagem em pixels,
ajustando a altura automaticamente para manter a escala.

### setAnchor(anchorX, anchorY)
Altera o pivo da imagem.
São usados valores entre 0 e 1,
sendo que 0;0 é o canto superior esquerdo da imagem.

Por padrão, o pivo é 0.5;0.5.

### setInteractive(isInteractive)
Altera se a imagem deve detectar interatividade.
Seus valores podem ser verdadeiro (true) ou falso (false).
Por padrão, imagens não são interativas.

### getScale()
Retorna o valor que representa a escala da imagem.

### getBrightness()
Retorna o valor do brilho da imagem.
