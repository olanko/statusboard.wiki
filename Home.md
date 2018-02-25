# Creating Phoenix project

```mix phx.new statusboard```

Postgres is needed and has to be installed. Also, there must be a user that has enough permissions to create a new database.

Go edit `config/dev.exs` and set database connection settings according to your postgres.

After that you can initialize ecto database:

```mix ecto.create```

Generating StatusItem Schema and create database table

```mix phx.gen.schema StatusItem items item_id:integer name:string status:string```

```mix ecto.migrate```

Start the Phoenix server in develop mode:

```mix phx.server```


