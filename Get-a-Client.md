To get a Mercadopago client instance with configured keys:

```ruby
Mercadopago.client
```

To get a Client with another keys than the keys setted on the [Configuration](https://github.com/fedebonisconti/mercadopago/wiki/Configuration) section:

```ruby
opts = {}
opts[:access_token] = MY_MERCADOPAGO_ACCESS_TOKEN
opts[:public_key] = MY_MERCADOPAGO_PUBLIC_KEY
Mercadopago.client(opts)
```
