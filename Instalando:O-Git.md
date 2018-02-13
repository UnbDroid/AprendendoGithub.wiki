Primeiro de tudo, temos que instalar o git na sua maquina. Se você está usando alguma distribuição Linux, por exemplo Ubuntu, você deve apenas digitar no seu terminal:

```sudo apt-get install git```

Depois de fazer isso, você tem que colocar seu nome e email nas configurações do git. Fazendo isso, o git saberá quem está mudando os arquivos. Para fazer isso, digite no terminal:

```
git config --global user.name SeuNome
git config --global user.email SeuEmail@OQue.com
git config --global credential.helper cache
```

Se você digitou errado, não se preocupe. Com o editor de texto nós consertaremos isso.