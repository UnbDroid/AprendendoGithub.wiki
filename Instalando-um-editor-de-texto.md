Para editar nossos arquivos, é necessário um bom editor de texto e ferramentas as quais são muito úteis. Porque a maioria das pessoas da Droid-UnB conhece o Sublime, nós o usaremos. Desta maneira, iremos mostrar como instalar o Sublime. Se você está usando outro editor de texto como ```Notepad++```, ```TextMate 2```, ```Kate``` ou ```Gedit```, talvez eles sejam muito bons e úteis, contudo não é garantido que esses editores de texto funcionem bem com o git.

[O site sublime](https://www.sublimetext.com/)

Se você está usando Ubuntu ou Debian, você deve apenas digitar os 5 comandos:

```
wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | sudo apt-key add -
sudo apt-get install apt-transport-https
echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list
sudo apt-get update
sudo apt-get install sublime-text
```

Se você está usando outra distribuição Linux, veja o link abaixo.

Estes comandos foram pegos através deste [link](https://www.sublimetext.com/docs/3/linux_repositories.html) em 27 de janeiro de 2018. Se não estiver funcionando, siga as instruções do site.