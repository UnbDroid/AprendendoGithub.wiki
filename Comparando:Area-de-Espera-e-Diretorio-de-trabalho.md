Para fazer a comparação entre a Área de espera e o Diretório de trabalho

Como o nome do nosso arquivo é ```nome.txt``` tanto nos commits, na Área de espera e no Diretório de trabalho, então será sempre o nosso exemplo.

Para fazer a diferença entre esses dois, temos o comando:

```
git diff -- nomes.txt
```

Vemos a imagem:

![](https://raw.githubusercontent.com/UnbDroid/AprendendoGithub/master/images/diff1.png)

Outra maneira de ver essa diferença é utilizar o comando:

```
git difftool -- nomes.txt
```

E vemos a imagem:

![](https://raw.githubusercontent.com/UnbDroid/AprendendoGithub/master/images/diff2.png)


Se quisermos uma visão mais ampla de todas as alterações feitas, basta retirar ```-- nomes.txt```, que o git entenderá que é para mostrar a diferença de todos os arquivos, não apenas de um.