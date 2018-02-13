# Arquivos rastreados

O git rastreia arquivos para manter seu controle.
Arquivos modificados são rastreados enquanto novos arquivos não são rastreados.
Para saber a lista de arquivos rastreados, digite dentro do repositório o comando:

```
git ls-files
```

É possivel fazer o commit de arquivos diretamente sem ter a necessidade de adicionalos à Área de espera. Contudo, o comando funciona somente com arquivos rastreados. Para fazer o commit:

```
git commit -am "Minha mensagem"
```

O comando ```-a``` indica que é para adicionar à Área de espera. Com esse comando, faz o commit diretamente.

![](https://raw.githubusercontent.com/UnbDroid/AprendendoGithub/master/GitTracked.png)

# Editando arquivos

# Adições recursivas

Às vezes são muitos arquivos que fizemos as mudanças e adicionar um a um pode ser cansativo. Para isso, usaremos a adição recursiva.
Utilizando o terminal, se quisermos adicionar todos os arquivos alterados com extensão ```.txt```, basta digitar o comando:

```
git add *.txt
```

O mesmo vale para arquivos PDFs, C, Python:

```
git add *.pdf
git add *.c
git add *.py
```

Agora, outra maneira de fazer a adição é através de pastas. Vamos supor que você tenha alterado diversos arquvios da pasta ```minhapasta```, para adiciona-los então basta digitar:

```
git add minhapasta/
```

# Exclusões de mudanças

Às vezes não queremos que algumas mudanças que fizemos sejam feitas, seja porque vimos que o ńovo código está errado ou que foi uma alteração inútil. Ou seja, queremos desfazer a alteração. Antes disso, frequentemente tinha-se que fazer a adição, fazer o commit do que interessa e clonar o repositório novamente: funciona, mas é feio e demorado.

Uma vez que foi feito o commit, a única maneira de desfazer a alteração é restaurando a versão anterior, o que veremos posteriormente.

Mas para os casos em que ainda não foi commit, ou seja, as alterações ainda estão no Espaço de trabalho ou na Área de espera, podemos desfazer as alterações. Vamos supor que o arquivo ```meuarquivo.txt``` esteja alterado na Área de espera e no Espaço de trabalho. Então existe a possibilidade de:

* Deletar ambas alterações
* Deletar a alteração do Espaço de trabalho
* Deletar a alteração da Área de Espera


Para informar qual arquivo queremos desfazer a alteração, utilizamos os comandos respectivamente:

* ```git reset HEAD myfile.txt```
* ```git checkout -- myfile.txt```

Até o momento, não conheço comando para o terceiro item, ou seja, para apenas retirar apenas da Área de espera e permanescer a mudança no Espaço de trabalho.