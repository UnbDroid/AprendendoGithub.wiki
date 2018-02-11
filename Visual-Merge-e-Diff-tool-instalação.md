Para uso posterior, temos que instalar uma ferramenta de diferenciação. A ferramenta a qual usaremos é o [P4Merge](https://www.perforce.com/products/helix-core-apps/merge-diff-tool-p4merge).

Para instalar a ferramente no Ubuntu, nós usaremos o tutorial: [How to install P4merge on Ubuntu](http://blogs.pdmlab.com/alexander.zeitler/articles/installing-and-configuring-p4merge-for-git-on-ubuntu/)

Primeiro de tudo, faça o download do arquivo selecionando as configurações do seu computador através do link: [Visual merge tool - Downloads](https://www.perforce.com/downloads/visual-merge-tool).

Depois de fazer isso, vá para a pasta onde o arquivo baixado está(no meu caso foi ```~/Downloads/```) e extraia o arquivo. Há uma pasta chamada ```p4v-2017.3.1601999``` e dentro desta contém duas pastas chamadas ```bin``` e ```lib```.
No terminal, digite os seguintes comandos:

```
sudo mkdir /opt/p4merge
sudo mv * /opt/p4merge
sudo ln -s /opt/p4merge/bin/p4merge /usr/local/bin/p4merge
```

Se você está usando outro sistema operacional, pesquise no google como instalar P4merge no seu sistema operacional.