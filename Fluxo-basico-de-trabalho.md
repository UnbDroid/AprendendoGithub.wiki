# Sobre o controle de versão

O git é poderoso e tem um bom controle de versão. Um exemplo de controle de versões é renomear os arquivos, isto é, temos na mesma pasta diversas do mesmo, como:

```
meuarquivo.txt
meuarquivo_18_02_03.txt
meuarquivo_18_01_27.txt
meuarquivo_18_01_16.txt
```

Onde o ```meuarquivo.txt``` é o mais recente. Mas isso é feio e dificil, isto é, um péssimo controle de versão. Usando a mesma ideia, temos os commits: cada commit é uma versão.

# O fluxo básico de trabalho

Há uma representação que chamamos de ```Fluxo básico de trabalho do Git``` e dentro dele temos 4 estágios que chamamos:

* Diretório de trabalho(Working Directory)
* Area de espera(Staging Area)
* Repositório(Repository)
* Repositório Remoto(Remote Repository)

Apenas o ultimo é ```Remoto``` e o resto são ```Locais```. Isto significa que apenas o quarto depende da internet e quem acessa o ```github.com``` verá apenas o ultimo.

A imagem abaixo mostra os 4 estágios.

![](https://camo.githubusercontent.com/2f9bc8ae52acf8f5bcf4217f4184fdcb0213eef6/68747470733a2f2f7777772e6769742d746f7765722e636f6d2f6c6561726e2f636f6e74656e742f30312d6769742f30312d65626f6f6b2f656e2f30312d636f6d6d616e642d6c696e652f30342d72656d6f74652d7265706f7369746f726965732f30312d696e74726f64756374696f6e2f62617369632d72656d6f74652d776f726b666c6f772e706e67)

Uma vez que você tem o repositório com o ```.git``` dentro, seu repositório está ```tracked```(rastreado) pelo git.

Isto significa que existem os 3 estágios dentro do repositório: Diretório de trabalho, Área de espera, Repositório.

Para entender sobre os 3 estágios, temos um exemplo. Suponhamos que temos 3 caixas:

* Caixa A significa Diretório de trabalho
* Caixa B significa Área de espera
* Caixa C significa os commits já feitos

Imagine que você tem a ultima versão do ```meuarquivo.txt``` no seu último comit e você mudou alguma coisa dentro dele.

Se você acabou de criar um repositório ou clonou algum, seu ```workspace```(área de trabalho) está limpo. Se sua área de trabalho está aberta, tudo que você vê dentro das pastas está dentro da pasta C.

## Créditos

[A primeira imagem](https://www.teaching-materials.org/github-desktop/github#/)
