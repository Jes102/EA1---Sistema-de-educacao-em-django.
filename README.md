EA1---Sistema-de-educacao-em-django.
Sistema web desenvolvido em Python e Django para cadastro e gerenciamento de alunos e cursos (relacionamento muitos-para-muitos), com painel no Django Admin e páginas HTML para listagem dos registros.
Sistema de Gestão Educacional (Django)

Aplicação web desenvolvida em **Python** e **Django** para o gerenciamento acadêmico de **Alunos** e **Cursos**, permitindo que um aluno esteja matriculado em múltiplos cursos simultaneamente (relacionamento *Many-to-Many*), com administração pelo **Django Admin** e exibição dos dados em páginas web.

# Funcionalidades

- **Cadastro de Cursos (`Curso`)**: armazenamento de título e descrição detalhada de cada curso.
- **Cadastro de Alunos (`Aluno`)**: armazenamento de nome, sobrenome, e-mail único e vínculo com múltiplos cursos.
- **Painel Administrativo (`Django Admin`)**: gerenciamento completo de alunos e cursos com busca, filtros laterais e seletor horizontal de matrículas.
- **Páginas Web**:
  - `/` — Painel inicial com resumo quantitativo de alunos e cursos cadastrados.
  - `/alunos/` — Tabela com todos os alunos cadastrados e os cursos em que estão matriculados.
  - `/cursos/` — Catálogo de cursos com descrição e total de alunos matriculados.

## Tecnologias Utilizadas

- **Python 3**
- **Django**
- **SQLite3** (banco de dados padrão para desenvolvimento)
- **HTML5 e CSS3** (Django Templates)

## Estrutura do Projeto

```text
sistema-educacao-django/
├── escola/                 # Configurações centrais do projeto Django
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── gestao/                 # Aplicação responsável pelos modelos, views e templates
│   ├── migrations/
│   │   ├── __init__.py
│   │   └── 0001_initial.py
│   ├── templates/
│   │   └── gestao/
│   │       ├── base.html
│   │       ├── index.html
│   │       ├── lista_alunos.html
│   │       └── lista_cursos.html
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
├── .gitignore
├── manage.py
├── requirements.txt
└── README.md
```



7. **rotas no navegador:**
   - **Início:** `http://127.0.0.1:8000/`
   - **Django Admin:** `http://127.0.0.1:8000/admin/`
   - **Lista de Alunos:** `http://127.0.0.1:8000/alunos/`
   - **Lista de Cursos:** `http://127.0.0.1:8000/cursos/`

## Autor

Desenvolvido por **José Erick Bento Costa** — Análise e Desenvolvimento de Sistemas (CESMAC).
