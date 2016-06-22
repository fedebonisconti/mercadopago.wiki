To get a Mercadopago client instance with configured keys:

    Mercadopago.client({})

To get a Client with another keys than keys setted on [Configuration](https://github.com/fedebonisconti/mercadopago/wiki/Configuration) section:

    opts = {}
    opts[:access_token] = MY_MERCADOPAGO_ACCESS_TOKEN
    opts[:public_key] = MY_MERCADOPAGO_PUBLIC_KEY
    Mercadopago.client(opts)

