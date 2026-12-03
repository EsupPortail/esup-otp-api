# esup-otp-api

esup-otp-api is a RESTful api using NodeJS to generate, send and verify one-time codes for [EsupPortail]

### Version
2.4.1

Runs on Node 24.20.0 and npm 11.19.0
We strive to remain compatible with all [maintained versions of Node.js](https://nodejs.org/fr/about/previous-releases) (currently 22, 24, and 26). 

### Requirement

Requires [Mongodb](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu)

```bash
sudo service mongod start
```

### Installation
- git clone https://github.com/EsupPortail/esup-otp-api.git
- npm install
- change the fields values in properties/esup.json to your installation, some explanations are in #how_to attributes and [CONFIGURATION.md](CONFIGURATION.md)
- in properties/esup.json, hostname of smtp server needs to be set to work
- node run

esup-otp-api runs in http, if you want a secure mode you will need a reverse proxy.

### Updating
It is recommended that you commit your customizations locally ([esup.json](properties/esup.json) and any other changes specific to your installation).\
You can then run `git pull -r` to fetch the latest versions from the Git repository.\
Or `git rebase xxx` to rebase your changes onto a specific commit or version. (For example, `git rebase v2.2.3`).\
In any case, run `npm install`, and read the [CHANGELOG.md](CHANGELOG.md) to see if the update requires additional steps.

### Behind Apache
- https 

```
RequestHeader set X-Forwarded-Proto https
RequestHeader set X-Forwarded-Port 443

<Location />
ProxyPass http://127.0.0.1:3000/
ProxyPassReverse http://127.0.0.1:3000/
</Location>
```

- websocket

```
RewriteEngine On
RewriteCond %{QUERY_STRING} transport=websocket [NC]
RewriteRule /(.*) ws://127.0.0.1:3000/$1 [P]
```

### API routes to be opened
esup-otp-api needs to be accessible.\
More specifically:
- Open "/users/\*" to the outside. These APIs are used by the mobile application for the push method, and by the browser for authentication.
- Open "/sockets/\*", "/js/\*", and "/public/\*" to the outside. These APIs are used by the browser for authentication.
- Open "/protected/\*" to esup-otp-manager and all applications relying on the API for authentication (CAS, IdP, etc.).
- Open "/admin/\*" to esup-otp-manager only.

If you wish, you can also open "/openapi.json" and "/api-docs/\*" to benefit from a swagger describing the main APIs.

### Systemd

```
[Unit]
Description=esup-otp-api nodejs app
Documentation=https://github.com/EsupPortail/esup-otp-api
After=network.target

[Service]
Type=simple
User=esup
WorkingDirectory=/opt/esup-otp-api
ExecStart=/usr/bin/node run
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### "push" method
#### "push" without Google Cloud serviceAccount (but without notification)
To use the "push" method without Google Cloud serviceAccount, but therefore without notifications:\
In esup.json, set "notification" to false, leave "pending" set to true, and leave "private_key" empty.

The user will not receive a push notification. He will have to open the application (on his smartphone) to validate (or not) the authentication.

#### Get Google Cloud serviceAccount
To obtain Google cloud serviceAccount, so that the user receives a notification on his smartphone, send a request to https://listes.esup-portail.org/sympa/compose_mail/esup-otp-demandepush

Specify "ESUP AUTH: serviceAccount" in the subject line. And specify in the message that it's a request for a service key for mobile notifications with Esup Auth.

Response in a few days (excluding weekends and school vacations).

### Tests
npm test

### ip location

Push method displays " à proximité de $city" on the mobile device.

It uses [ip-location-api](https://github.com/sapics/ip-location-api) to get city location from browser IP.

This nodejs module is downloading & computing files into node_modules/ip-location-api/data/1kw/ through an internal task ran twice weekly.

Details:
- to update manually those files, run `ILA_FIELDS=city npm run updatedb`
- where `city` comes from [ip_location.reload](https://github.com/EsupPortail/esup-otp-api/blob/master/methods/push.js#L50)
- the directory data/1kw is computed from those fields (cf ip-location-api [code](https://github.com/sapics/ip-location-api/blob/95b7329db402b5872473f48c90469c2d77de23e2/src/setting.mjs#L167))

### See also
- [esup-otp-manager](https://github.com/EsupPortail/esup-otp-manager)
- [esup-otp-cas](https://github.com/EsupPortail/esup-otp-cas)
- [esup-otp-cas-server](https://github.com/EsupPortail/esup-otp-cas-server)

License
----

Please see the file called `LICENSE`.
