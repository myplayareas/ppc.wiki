# Construindo a aplicação Web

Optei por escolher o microframework Flask por que é um framework mais simples e exige um menor conjunto de dependências e bibliotecas para trabalhar com o ambiente http para request e response. 

O Flask usa o padrão MTV (Model Template View) e com isso, nossa aplicação vai seguir as convenções recomendadas pelo Flask. 

Segue a estrutura base da aplicação com seus diretórios e arquivos mais importantes: 

![Estrutura do repositório da aplicação](https://github.com/myplayareas/ppc/blob/main/out/docs/app_tree_structure/app_tree_structure.png)

Logo abaixo segue a figura que representa os pacotes e relacionamentos das principais classes e componentes da aplicação: 

![Diagrama de Classes e Pacotes](https://github.com/myplayareas/ppc/blob/main/out/docs/architecture_overview/Class%20Diagram%20RepositoryAnalysis.png)

As páginas html ficam na pasta template. Essas páginas html são renderizadas nos controladores via render_template(). Por exemplo, para exibir a tela de login o controlador main.py chama a login(): 

```python:
@bp.route('/login', methods=('GET', 'POST'))
def login():
...
   render_template("auth/login.html")
```