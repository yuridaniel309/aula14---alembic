# configurar o alembic

# instalar a biblioteca
# pip install sqlalchemy alembic

# no terminal  inicie o alembic
# python -m alembic init alembic

# configurando a conexão com o db
# --------------------------------------

# abra o arquivo alembic.ini
# e procure a linha com essa informação:
# sqlalchemy.url = driver://user:pass@localhost/dbname

 # abre  o arquivo:
 # alembic/env.py

 # importe a base  no arquivo env.py
 # from models import Base
 # encontre a linha com:
 # target_metadata = None 
 # e altere para:
 # target_metadata = Base.metadata

 # criando as migrações - qualquer alteração no banco
 # -----------------------------------------------------

 # no terminal rodar o comando:
# python -m alembic revision --autogenerate -m "criando as tabelas"
    