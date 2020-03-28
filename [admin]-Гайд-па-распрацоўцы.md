1. Нагадаем для распрацоўкі карыстаемся галінай [dev](https://github.com/konstbel/landing/tree/dev) 
2. Сэрвіс знаходзіцца ў [тэчцы](https://github.com/konstbel/landing/tree/dev/admin) `admin`

## Бэкэнд
знаходзіцца ў каталёге `admin/backend` i уяўляе з сабе express.js прыкладанне якое заховывае імэйлы падпісантаў, стасуецца с базай дадзенных `postgresql` і другімі сэрвісамі.

### як запусціць

```bash
cd admin # go to the admin catalog
cp .env.dist .env # fill the required variables
docker-compose up # start backend_web and db services
./infrastructure/bootstrap_db.sh admin@example.com qwerty12345 # bootstrap the database structure and add admin user with given email and password
```
сервер будзе слухаць на парту 3000

## Карысныя спасылкі
* Як паставіць докер (???) сваімі рукамі
* Як паставіць [psql](https://tecadmin.net/install-postgresql-server-on-ubuntu/) сваимі рукамі