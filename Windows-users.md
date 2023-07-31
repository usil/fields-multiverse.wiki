## Without Docker

- Start mysql and create a database called **fields_multiverse**
- Install nodejs
- Clone this repository branch 1.0.1
- Create an .env file with this content but setting your own values instead "changeme" 

```
HOST=0.0.0.0
PORT=1337
ADMIN_JWT_SECRET="changeme"
API_TOKEN_SALT="changeme"
APP_KEYS="toBeModified1,toBeModified2"
NODE_ENV="production"
DATABASE_CLIENT="mysql"
DATABASE_HOST="localhost"
DATABASE_PORT=3306
DATABASE_NAME="fields_multiverse"
DATABASE_USERNAME="changeme"
DATABASE_PASSWORD="changeme"
DATABASE_SSL=false
JWT_SECRET=changeme
```
- then

```
npm install
npm run start
```
- go to : http://localhost:1337/admin

## With docker

Follow this steps https://github.com/usil/fields-multiverse/tree/1.0.1-snapshot#demo-mode 

> Note: If you have another mysql instance, change the variable **FIELDS_MULTIVERSE_DATABASE_PORT** to 3307 instead the default 3306