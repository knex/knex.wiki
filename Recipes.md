## Connecting to MSSQL on Azure SQL Database

`{encrypt: true}` should be included in options branch of connection configuration:


```
knex({
  client : 'mssql',
  connection: {
    database: 'mydatabase',
    server: 'myserver.database.windows.net',
    user: 'myuser',
    password: 'mypass',
    port: 1433,
    connectionTimeout: 30000,
    options: {
      encrypt: true
    }
  }
});
```

[See all of node-mssql's connection options](https://github.com/tediousjs/node-mssql#configuration-1)