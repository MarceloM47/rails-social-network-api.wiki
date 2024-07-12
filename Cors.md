# Configuring CORS (Cross-Origin Resource Sharing)

CORS (Cross-Origin Resource Sharing) is a mechanism that allows your web application to make requests to a different domain than the one that served the web page. This is important for enabling your frontend app to communicate with your backend API.

## Configuration File

The CORS configuration is handled in the `config/initializers/cors.rb` file in a Rails application. Below is an example configuration file and a detailed explanation of its components:

### cors.rb

```ruby
# Be sure to restart your server when you modify this file.

# Avoid CORS issues when API is called from the frontend app.
# Handle Cross-Origin Resource Sharing (CORS) in order to accept cross-origin Ajax requests.

Rails.application.config.middleware.insert_before 0, Rack::Cors do
  allow do
    origins "https://example.com", "https://another-example.com"

    resource "*",
      headers: :any,
      methods: [:get, :post, :put, :patch, :delete, :options, :head],
      credentials: true
  end
end
```

* **allow do ... end Block:** This block specifies the rules for handling CORS requests.

* **origins:** Specifies the allowed origins that can make cross-origin requests to the server. You can specify multiple origins by separating them with commas. For example:

```ruby
origins "https://example.com", "https://another-example.com"
```

* You can also use wildcards to allow subdomains. For example:

```ruby
origins "https://*.example.com"
```

* **resource:** Specifies the resources and HTTP methods that are permitted in the cross-origin requests.
* "*": This wildcard allows access to all resources on the server. If you want to restrict access to specific resources, you can specify the paths. For example:

```ruby
resource "/api/*",
  headers: :any,
  methods: [:get, :post, :options],
  credentials: true
```

* **headers:** Specifies which headers are allowed in the request. The value :any allows any headers. You can also specify specific headers. For example:

```ruby
headers: ["Content-Type", "Authorization"]
```

* **methods:** Specifies the HTTP methods that are allowed. This example permits :get, :post, :put, :patch, :delete, :options, and :head methods. You can adjust this to only allow the methods you need. For example:

```ruby
methods: [:get, :post]
```

* **credentials:** When set to true, this option allows cookies and other credentials to be included in requests. This is usually required for authentication. Ensures that cookies are sent with cross-origin requests if the server allows it.