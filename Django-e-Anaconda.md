### Criação do ambiente virtual

`conda create -n RoboticaPA django`

`conda activate RoboticaPA`

### Criação de projetos e aplicações

`django-admin startproject Nome_Projeto`

`python manage.py startapp Nome_Aplicacao`

### Persistência do banco de dados

`python manage.py makemigrations`

`python manage.py migrate`

### Rodar o servidor

`python manage.py runserver`