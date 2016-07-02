Response object has `status` and `response` attributes. `status` represents the request response code and `response` represents the request body.

e.g:
````ruby
r = Mercadopago.client.payment_methods(:get)
r.status
=> "200"
r.response
=> { hash with API response }
```

Also, to support [Mercadopago's ruby-sdk](https://github.com/mercadopago/sdk-ruby), it has defined `[]` and `to_h` methods.

e.g:
```ruby
r = Mercadopago.client.payment_methods(:get)
r[:status]
=> "200"
r[:response]
=> { hash with API response }
```
