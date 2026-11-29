EA1e2---Sistema-de-educacao-em-django.

Sistema web desenvolvido em Python e Django para cadastro e gerenciamento de alunos e cursos (relacionamento muitos-para-muitos), com painel no Django Admin e páginas HTML para listagem dos registros.
Sistema de Gestão Educacional (Django)

Aplicação web desenvolvida em **Python** e **Django** para o gerenciamento acadêmico de (Alunos) e (Cursos), permitindo que um aluno esteja matriculado em múltiplos cursos simultaneamente (relacionamento *Many-to-Many*), com administração pelo **Django Admin** e exibição dos dados em páginas web.

# Funcionalidades

Cadastro de Cursos (Curso): registro de título e descrição.

Cadastro de Alunos (Aluno): registro de nome, sobrenome, e-mail único e matrícula em múltiplos cursos.

Cadastro de Produtos (Produto): registro de nome, descrição, preço e validade.

Template Base (base.html): estrutura comum das páginas com o bloco {% block content %}{% endblock %}.

Formulário e View de Produto: ProdutoForm em forms.py (ModelForm) e view produto_new(request) em views.py para validar e salvar novos produtos no banco de dados.

Rotas disponíveis:

/ — Visão geral com totais cadastrados.

/alunos/ — Listagem de alunos e seus cursos matriculados.

/cursos/ — Listagem de cursos e quantidade de alunos.

/produtos/ — Listagem de produtos cadastrados.

/produtos/novo/ — Formulário web para cadastrar um novo produto.

## Tecnologias Utilizadas

- **Python 3**
- **Django**
- **SQLite3** (banco de dados padrão para desenvolvimento)
- **HTML5 e CSS3** (Django Templates)

## Estrutura do Projeto

```text
├── escola/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── gestao/
│   ├── migrations/
│   │   ├── __init__.py
│   │   └── 0001_initial.py
│   ├── templates/
│   │   └── gestao/
│   │       ├── base.html
│   │       ├── index.html
│   │       ├── lista_alunos.html
│   │       ├── lista_cursos.html
│   │       ├── produto_edit.html
│   │       └── produto_list.html
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
├── .gitignore
├── manage.py
├── requirements.txt
└── README.md




7. **rotas no navegador:**
Página inicial: http://127.0.0.1:8000/

Cadastro de produto sem Admin: http://127.0.0.1:8000/produtos/novo/

Listagem de produtos: http://127.0.0.1:8000/produtos/

Listagem de alunos: http://127.0.0.1:8000/alunos/

Listagem de cursos: http://127.0.0.1:8000/cursos/

Painel administrativo: http://127.0.0.1:8000/admin/

## Autor

feito por **José Erick Bento Costa** 
