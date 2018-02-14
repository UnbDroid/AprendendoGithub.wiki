


```
git diff --staged HEAD -- nomes.txt
```

Vemos a imagem:

![](https://raw.githubusercontent.com/UnbDroid/AprendendoGithub/master/images/diff5.png)

Outra maneira de ver essa diferença é utilizar o comando:

```
git difftool --staged HEAD -- nomes.txt
```

E vemos a imagem:

![](https://raw.githubusercontent.com/UnbDroid/AprendendoGithub/master/images/diff6.png)

Se quisermos uma visão mais ampla de todas as alterações feitas, basta retirar ```-- nomes.txt```, que o git entenderá que é para mostrar a diferença de todos os arquivos, não apenas de um.