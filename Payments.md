## Available methods:

* [GET](#GET)
* [CREATE](#CREATE)
* [REFUND](#REFUND)
* [CANCEL](#CANCEL)
* [SEARCH](#SEARCH)


### GET

The `get` method only needs payment's `id` as required argument. 

```ruby
mp.payment(:get, { id: "1234" })
```

### CREATE

The `create` methods needs as required argument the following fields: `transaction_amount`, `token`, `description`, `installments`, `payment_method_id`, `payer's email`

```ruby
mp.payment(:create, { transaction_amount: 100, token: "ff8080814c11e237014c1ff593b57b4d", description: "Title of what you are paying for", installments: 1, payment_method_id: "visa", payer: { email: "test_user_19653727@testuser.com" } } )
```

### REFUND 

The `refund` method only needs payment's `id` as required argument. 

```ruby
mp.payment(:refund, { id: "1234" })
```

### CANCEL

The `cancel` method only needs payment's `id` as required argument. 

```ruby
mp.payment(:cancel, { id: "1234" })
```

### SEARCH

To `search` a payment though Mercadopago's API, checkout filter parameters within [this page](https://www.mercadopago.com.ar/developers/es/api-docs/account/payments/search/).

```ruby
mp.payment(:search, filters_to_search)
```