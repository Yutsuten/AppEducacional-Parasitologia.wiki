A classe Background é a classe que representa o fundo da cena.
Esta classe herda todas as caracteristicas da classe Image.

Para instanciar o fundo em determinada cena, utilize a sintaxe a seguir:

```javascript
scene[numeroDaCena].background = new Game.Background("imagemDoBackground.jpg");
```

Por questão de segurança,
vários métodos da classe Image foram desabilitados para esta classe.
As classes desabilitadas são:

- setPosition
- setScale
- setZorder
- setRotation
- setHeight
- setWidth
- setAnchor
- changeScale
- move
- addGlow
- removeGlow
- disable
- enable
