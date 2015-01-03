When using Knex's [stream interface](http://knexjs.org/#Interfaces-Streams), you can typically just `pipe` the return stream to any writable stream. However, with [`HTTPIncomingMessage`](http://nodejs.org/api/http.html#http_http_incomingmessage), you'll need to take special care to handle aborted requests.

An `HTTPIncomingMessage` object is typically called `request`. This is the first argument in `'request'` events emitted on `http.Server` instances. [Express's `req`](http://expressjs.com/4x/api.html#request) implements a compatible interface and Hapi exposes this object on [its request objects](http://hapijs.com/api#request-object) as `request.raw.req`. 

You need to explicitly handle the case where an `HTTPIncomingMessage` is closed prematurely when streaming from a database with Knex. The easiest way to cause this is:

1. Visit an endpoint that takes several seconds to fully transmit a response
2. Close the browser window immediately after beginning the request

When this happens while you are streaming a query to a client, you need to manually tell Knex that it can release the database connection in use back to the connection pool.

```js
server.on('request', function (request, response) {
  var stream = knex.select('*').from('items').stream();
  request.on('close', stream.end.bind(stream));
});
```