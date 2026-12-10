### Base .Devcontainer Setup for Python Development that facilitates simple Codespaced Development environment

Base container setup for working with python and azure in Github Codespaces

# Check Codespace IP
curl ifconfig.me

# Format for server name
AZURE_SQL_SERVER = tcp:"servername".database.windows.net,1433

# Check Credentials 
 printf 'Server: %s\nDatabase: %s\nUser: %s\nPassword: %s\n' \
  "$AZURE_SQL_SERVER" "$AZURE_SQL_DATABASE" "$AZURE_SQL_USER" "$AZURE_SQL_PASSWORD"

  
