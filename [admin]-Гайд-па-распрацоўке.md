Сэрвіс знаходзіцца ў каталёге `admin`

## Бэкэнд
знаходзіцца ў каталёге `admin/backend` i уяўляе з сабе express.js прыкладанне якое заховывае імэйлы падпісантаў, стасуецца с базай дадзенных `postgresql` і другімі сэрвісамі.

### як запусціць

```bash
cd admin
docker-compose up
./infrastructure/bootstrap_db.sh admin@example.com qwerty12345
```
сервер будзе слухаць на парту 3000