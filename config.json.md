To configure `gulp deploy` and `gulp serve`, you'll need to edit `config.json`.

```
{
  "proxy": "scotch.dev",
  "hostname": "server-domain",
  "destination": "path-to-server-theme"
}
```

For `gulp serve`, you'll need to edit the `proxy` to your local development address. I use `scotch.dev`. You could also use `192.168.33.10` or any other appropriate setting for your vagrant machine.

For `gulp deploy`, you'll need to edit `hostname` and `destination`. An example could be:

```
{
  "proxy": "scotch.dev",
  "hostname": "new.your-domain.com",
  "destination": "/srv/users/serverpilot/apps/your-project/public/wp-content/themes/starter-theme"
}
```