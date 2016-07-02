## Available methods:

##### get: 
```ruby
mp.payment(:get, { id: "1234" })
```

##### create: 
```ruby
mp.payment(:create, { transaction_amount: 100, token: "ff8080814c11e237014c1ff593b57b4d", description: "Title of what you are paying for", installments: 1, payment_method_id: "visa", payer: { email: "test_user_19653727@testuser.com" } } )
```

##### refund: 
```ruby
mp.payment(:refund, { id: "1234" })
```

##### cancel: 
```ruby
mp.payment(:cancel, { id: "1234" })
```

##### search: 
```ruby
mp.payment(:search, filters_to_search)
```