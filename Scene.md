Esta é classe que simboliza uma cena no jogo.

Para instanciar uma cena, basta usar a seguinte sintaxe:

```javascript
scene[numeroDaCena] = new Game.Scene();
```

## Métodos
### setSubtitle(text)
Coloca legenda no centro inferior da tela com o texto passado em seu parâmetro.

### setMusic(musicDirectory)
Adiciona uma música à cena.

A música será tocada quando a cena estiver ativa.

### setBackgroundMaskColor(red, green, blue)
Permite adicionar uma camada colorida em cima do background.

Por padrão esta camada é branca e invisível (alpha = 0).

### setBackgroundMaskAlpha(newAlpha)
Altera o alpha da camada colorida em cima do background.

### changeBackgroundMaskAlpha(newAlpha, time)
Altera o alpha da camada colorida em cima do background
durante o tempo determinado no segundo parâmetro.
