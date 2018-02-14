Agora se queremos comparar dois branches, basta colocar os nomes deles à frente do comando ```git diff```.

```
git diff master origin/master -- nomes.txt
```

Vemos a imagem:

![](https://raw.githubusercontent.com/UnbDroid/AprendendoGithub/master/images/diff9.png)

Outra maneira de ver essa diferença é utilizar o comando:

```
git difftool master origin/master
```

E vemos a imagem:

![](https://raw.githubusercontent.com/UnbDroid/AprendendoGithub/master/images/diff10.png)


Assim como nos outros tutoriais, se quisermos ver apenas as alterações de um arquivo, então basta adicionar ```-- nome.txt``` à frente do comando.