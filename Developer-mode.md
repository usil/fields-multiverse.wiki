## Developer mode

- Configure the [Requirements](#requirements)
- Create a database inside mysql instance with name "fields_multiverse_db"
- create .env file and copy content of https://github.com/usil/fields-multiverse/wiki/Env-variables-Generic customizing with your own values

- Excute this for Linux, mac, and windows git bash:

```sh
export $(cat .env | xargs)
npm install
npm run develop
```

If you are using powershell load the **.env** file with https://stackoverflow.com/a/72236585/3957754