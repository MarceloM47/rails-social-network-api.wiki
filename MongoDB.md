# The connection file is located in:
`rails-social-network-api/config/mongoid.yml`

## Run MongoDB Locally

If you are running MongoDB locally without authentication:

```yml
development:
  clients:
    default:
      database: social_network_development
      hosts:
        - localhost:27017
      options:
        server_selection_timeout: 5000
```

If you are running MongoDB locally with authentication:

```yaml
development:
  clients:
    default:
      uri: mongodb://your_username:your_password@localhost:27017/social_network_development
      options:
        server_selection_timeout: 5000

```

<br>

## Use MongoDB Atlas

```yml
development:
  clients:
    default:
      uri: mongodb+srv://<username>:<password>@<cluster-url>/<database-name>?retryWrites=true&w=majority&appName=your-app-name
      options:
      server_selection_timeout: 5000
```
