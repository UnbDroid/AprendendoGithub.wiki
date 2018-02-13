Agora que sabemos como criar um repositório git, nós iremos aprender sobre como fazer parte de um repositório já existente.

Nosso repositório existente é o [AprendendoGithub](https://github.com/UnbDroid/AprendendoGithub).

Para trabalhar em algum repositório existente, você deve ter ele em seu próprio computador. Então, nós iremos criar uma cópia, isto é, clonar um repositório. Para fazer isso, digite os comandos:

```
cd ~/GitHub/
git clone https://github.com/UnbDroid/AprendendoGithub
```

Sempre que você precisar clonar algum repositório, você pode ir para o navegador e compiar o link ```url``` e colar o ```url``` depois do comando ```git clone```.

Depois de fazer isso, você tem sua própria cópia no seu computador. Você pode trabalhar nele mas tudo que você alterar neste repositório não mudará o repositório da internet a menos que você diga ao git para fazer isso. Nós iremos explicar isso com mais detalhes mais para frente.

Até este momento, nós temos apenas um repositório clonado. Existem 3 maneiras para trabalhar em um repositório:

* Você faz mudanças e nada acontece no repositório da internet;
* Você faz mudanças e suas mudanças serão enviadas para o repositório da internet mas você deve ter a permissão de alguém para aprovar tais mudanças, neste caso você é um contribuidor;
* Você faz mudanças e você é um colaborador, então suas mudanças irão aparecer instantaneamente.

Para fazer parte de algum repositório, você deve ser um colaborador. Se não, você é um contribuidor e sempre deverá ter permissões para fazer qualquer mudança. Por exemplo, olhe para o [Repositório Retropi](https://github.com/RetroPie/RetroPie-Setup) o qual existem apenas [4 colaboradores](https://github.com/orgs/RetroPie/people) e [87 contribuidores](https://github.com/RetroPie/RetroPie-Setup/graphs/contributors).

Existem apenas dois tipos de "conta": pessoal(como a sua) e organização(como a Droid). Para ver os membros da Droid, [clique aqui](https://github.com/orgs/UnbDroid/people).
Se você está fazendo parte de uma organização(e se tornar um membro), você deve ter a permissão de um dono da organização. Com isso você pode editar qualquer arquivo em qualquer repositório da organização
Se você está fazendo parte do repositório de alguém, você deve pedir para ele o fazer um colaborador.

Para se tornar um colaborador peça ao dono do repositório/dono da organização. Esta maneira de fazer mudanças e aprova-las ou não veremos mais adiante.