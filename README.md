# RPG Pobre

Aplicacao web simples para criar e organizar fichas de personagens de RPG. Cada conta acessa apenas as fichas que criou.

## Desenvolvimento local

1. Crie e ative um ambiente virtual.
2. Instale as dependencias com `pip install -r requirements.txt` dentro de `cris_local`.
3. Execute `python manage.py migrate` e depois `python manage.py runserver`.
4. Acesse `http://127.0.0.1:8000/` e crie uma conta.

## Deploy

O arquivo `render.yaml` configura o servico web e o banco PostgreSQL no Render. Consulte as condicoes atuais do plano escolhido antes de guardar dados importantes.
