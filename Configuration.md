Keys can be set via environment variables:

    export MERCADOPAGO_ACCESS_TOKEN=MY_MERCADOPAGO_ACCESS_TOKEN
    export MERCADOPAGO_PUBLIC_KEY=MY_MERCADOPAGO_PUBLIC_KEY

Or using the `configure` method:

    Mercadopago.configure do |config|
      config.access_token = MY_MERCADOPAGO_ACCESS_TOKEN
      config.public_key = MY_MERCADOPAGO_PUBLIC_KEY
    end

Also, if you are using Rails 4+. They can be set using the [_secrets.yml_](http://guides.rubyonrails.org/4_1_release_notes.html#config-secrets-yml) file.

    development:
      mercadopago:
        access_token: MY_MERCADOPAGO_ACCESS_TOKEN
        public_key: MY_MERCADOPAGO_PUBLIC_KEY
    test:
      mercadopago:
        access_token: MY_MERCADOPAGO_ACCESS_TOKEN
        public_key: MY_MERCADOPAGO_PUBLIC_KEY
    production:
      mercadopago:
        access_token: <%= ENV['MERCADOPAGO_ACCESS_TOKEN'] %>
        public_key: <%= ENV['MERCADOPAGO_PUBLIC_KEY'] %>
