Primeiro de tudo, uma vez que temos o git instalado, isso não funciona por si só. Isto é, cada diretório que nós trabalhamos em nosso computador não é controlado pelo git e se quisermos usar git em algum diretório, temos que dizer isso para o git.

Uma vez que já tenhamos dito para o git para rastrear o diretório, todos os arquivos, pastas e subpastas recursivamente dentro dele. Na ```pasta principal``` há uma pasta invisivel chamada ```.git``` que controla seus arquivos e não importa essa pasta, é apenas para configurações e não iremos mudar isso. O importante é apenas saber que essa pasta faz o controle. 

Se você quiser ver se algum repositório está ```tracked```(rastreado) pelo git, existem duas maneiras para ver isso.:

* Você pode abrir o terminal e digitar o comando ```git status```. Se você ver a mensagem ```Not a git repository```, o git não está rastreando o diretório. 
* Você pode ver a pasta ```.git``` na ```pasta principal``` pressionando ```Ctrl+H``` no seu gerenciador de arquivos, ou escrevendo ```ls -a``` no terminal.

O que fazemos para dizer ao git? Temos um único comando:

```git init```

Primeiro, va para a pasta de trabalho, onde seus arquivos e repositórios git ficarão. No nosso caso, criaremos uma pasta chamada ```Git``` na nossa ```home```. Para fazer isso, digite os comandos:

```
mkdir ~/Git
cd ~/Git/
```

Agora, o nome do nosso projeto(ou nome do repositório se preferir) é ```AprenderGit```. Para fazer isso, digite os comandos:

```
mkdir AprenderGit
cd AprenderGit
git init
```

Então, nosso primeiro repositório está criado. Todos os arquivos(até este momento não há arquivos dentro) dentro da pasta ```~/Git/AprenderGit/``` são rastreados pelo git. Para ver se o git está realmente funcionando, digite ```git status```, se tudo está funcionando bem, você receberá a mensagem:

```
On branch master

Initial commit

nothing to commit (create/copy files and use "git add" to track)
```

![](https://raw.githubusercontent.com/UnbDroid/AprendendoGithub/master/images/gitinit.gif)