## Connecting to MSSQL in SQL Azure

{encrypt: true} should be included in options branch of connection configuration:

`knex({`
  `client : 'mssql',`
  `connection: {`
    `database : 'mydatabase',`
    `server : 'myserver.database.windows.net',`
    `user : 'myuser',`
    `password : 'mypass',`
    `options: {`
        `port: 1433,`
        `encrypt: true`
    `}`
  `}`
`});`