Imagens por padrão tem seu pivo no centro da imagem
(posicionar uma imagem na origem 0;0, por exemplo, deixará seu centro naquela posição),
e não são interativas.

Para instanciar uma imagem, basta usar a seguinte sintaxe:

```javascript
variavel = new Game.Image("nomeDaImagem.png");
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

### changeAlpha(newAlpha, time)
Altera o valor de alpha (transparência) da imagem para um novo alpha (newAlpha),
sendo que esta alteração irá acontecer durante o tempo determinado em *time* (milissegundos).

### changeBrightness(newBrightness, time)
Altera o valor do brilho da imagem para um novo brilho (newBrightness),
sendo que esta alteração irá acontecer durante o tempo determinado em *time* (milissegundos).

### changeScale(newScale, time)
Altera o valor da escala da imagem para uma nova escala (newScale),
sendo que esta alteração irá acontecer durante o tempo determinado em *time* (milissegundos).

### move(newX, newY, time)
Move a imagem para uma nova coordenada (newX, newY),
sendo que esta alteração irá acontecer durante o tempo determinado em *time* (milissegundos).

### addGlow(strength)
Adiciona um brilho no contorno da imagem.
Por padrão, *strength* tem valor 10.

### removeGlow()
Remove o brilho no contorno da imagem.

### enable()
Habilita a imagem e permite que ela fique visível ao usuário.

### disable()
Desabilita a imagem, como se ela não existisse mais.

### onMouseOver()
Função que é chamada quando o usuário passa o mouse em cima da imagem.

Só funciona se a imagem for interativa.

### onMouseOut()
Função que é chamada quando o usuário tira o mouse de cima da imagem.

Só funciona se a imagem for interativa.

### onClick()
Função que é chamada quando o usuário clica na imagem.

Só funciona se a imagem for interativa.
