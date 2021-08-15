# Construindo a aplicação Web

Optei por escolher o microframework Flask por que é um framework mais simples e exige um menor conjunto de dependências e bibliotecas para trabalhar com o ambiente http para request e response. 

O Flask usa o padrão MTV (Model Template View) e com isso, nossa aplicação vai seguir as convenções recomendadas pelo Flask. 

Segue a estrutura base da aplicação com seus diretórios e arquivos mais importantes: 

![Estrutura do repositório da aplicação](https://github.com/myplayareas/ppc/blob/main/out/docs/app_tree_structure/app_tree_structure.png)

Logo abaixo segue a figura que representa os pacotes e relacionamentos das principais classes e componentes da aplicação: 

![Diagrama de Classes e Pacotes](https://github.com/myplayareas/ppc/blob/main/out/docs/architecture_overview/Class%20Diagram%20RepositoryAnalysis.png)

As páginas html ficam na pasta template. Essas páginas html são renderizadas nos controladores via render_template(). Por exemplo, para exibir a tela de login o controlador main.py chama a função login(): 

```python:
@bp.route('/login', methods=('GET', 'POST'))
def login():
...
   render_template("auth/login.html")
```

Cada usuário da aplicação pode registrar um ou vários repositórios git para serem cadastrados e analisados. A aplicação possui uma fila compartilhada que recebe todos os repositórios git de todos os usuários da aplicação. Assim que o(s) repositório(s) e/são enfileirados eles também são salvos no banco com o status de registrado. Logo abaixo segue a figura que representa o fluxo de cadastro de repositórios git pelos seus usuários. 

![Diagrama de Sequência do fluxo de cadastro de repositório(s)](https://github.com/myplayareas/ppc/blob/main/out/docs/sequence%20cadastrar%20repositorio/sequence%20cadastrar%20repositorio.png)

A aplicação implementa um consumidor que analisa a fila compartilhada de repositórios. Caso tenha pelo menos um repositório enfileirado, o processo consumidor remove o repositório da fila e faz as ações de cloning, análise dos commits e atualiza o status do repositório no banco como analisado. Também existe uma fila auxiliar que guarda os detalhes das análises de cada repositório para logo depois ser gerado um arquivo JSON e salvo no file system. Logo abaixo segue a figura que representa o fluxo de consumo de repositório da fila.

![Diagrama de Sequência do fluxo de análise de repositório(s](https://github.com/myplayareas/ppc/blob/main/out/docs/sequence%20analisar%20repositorio/sequence%20analisar%20repositorio.png)

Architecture documentation is available on [Docs](https://github.com/myplayareas/ppc/tree/main/docs/architecture)