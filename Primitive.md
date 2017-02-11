Esta é classe base para fazer desenhos simples que o PIXI suporta.

Não foi implementado interatividade com estes desenhos.

## Métodos
### setPosition(coordX, coordY)
Posiciona a imagem na coordenada desejada.

O canvas do qual as imagens podem ser desenhadas tem o tamanho de 1920x1080.

### setAlpha(newAlpha)
Altera a transparência do desenho.
Desenho opaco tem alpha = 1,
enquanto desenho totalmente transparente tem alpha = 0.

### setZorder(newZorder)
Altera a ordem com que o desenho será desenhado.
Por padrão, z-order tem valor 5.

Desenhos com z-order maior serão desenhados primeiro,
enquanto desenhos com z-order menor serão desenhados depois.
O que é desenhado depois pode encobrir desenhos que foram desenhados antes.

A comparação é com a distância do observador.
Quanto mais próximo (valor menor),
menor a chance daquele objeto ser encoberto.

Por padrão o background tem z-order de valor infinito,
afinal todo o resto fica na frente dele.

### setColor(red, green, blue)
Permite pintar o desenho de uma cor.
As cores do RGB podem variar de 0 a 255.

### setRotation(newRotation)
Rotaciona o desenho.

A rotação é dada é graus no sentido horário.

### changeAlpha(newAlpha, time)
Altera o valor de alpha (transparência) da imagem para um novo alpha (newAlpha),
sendo que esta alteração irá acontecer durante o tempo determinado em *time* (milissegundos).

### enable()
Habilita a imagem e permite que ela fique visível ao usuário.

### disable()
Desabilita a imagem, como se ela não existisse mais.
