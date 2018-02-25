# Creating Phoenix project

> mix phx.new statusboard

Postgres is needed and has to be installed. Also, there must be a user that has enough permissions to create a new database.

Go edit `config/dev.exs` and set database connection settings according to your postgres.

After that you can initialize ecto database:

> mix ecto.create

