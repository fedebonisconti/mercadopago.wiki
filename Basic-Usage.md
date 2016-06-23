Here is an example of how to use this wrapper:

    mp = Mercadopago.client
    mp.payment(:get, {id: "1234"})

Using `payment` method on a Mercadopago::Client's instance, it will reach the **payments** endpoint at Mercadopago's API.

This method will return a hash like:

    { 
      status: 200,
      response: { ... }
    }