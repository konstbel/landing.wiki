## Агульная схема 

![Alt text](https://g.gravizo.com/g?digraph%20scheme%20{{node%20%20%20%20[shape%20=%20rectangle];repo%20%20%20%20[shape%20=%20plaintext%20label=%3C%3CTABLE%20BORDER=%220%22%20CELLBORDER=%221%22%20CELLSPACING=%220%22%3E%3CTR%3E%3CTD%20colspan=%223%22%20port=%22main%22%3EGit-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B9%3C/TD%3E%3C/TR%3E%3CTR%3E%3Ctd%20port=%22content%22%3E%D0%9A%D0%BE%D0%BD%D1%82%D0%B5%D0%BD%D1%82%3C/td%3E%3Ctd%3E%D0%90%D0%B4%D0%BC%D0%B8%D0%BD%D0%BA%D0%B0%3C/td%3E%3Ctd%20port=%22layout%22%3E%D0%92%D0%B5%D1%80%D1%81%D1%82%D0%BA%D0%B0%3C/td%3E%3C/TR%3E%3C/TABLE%3E%3E];cms%20%20%20%20%20%20%20%20[label%20=%20%22CMS%20-%20forestry.io%22]production%20[label%20=%3C%D0%A1%D0%B5%D1%80%D0%B2%D0%B5%D1%80%20svezhyvecer.by%20%3Cbr/%3E%20%D0%A5%D0%BE%D1%81%D1%82%D0%B8%D0%BD%D0%B3%20Netlify%3E]}rankdir=LR;size=%2220,5%22cms%20-%3E%20repo:content%20%20[%20label%20=%20%22%D0%92%D0%B5%D1%82%D0%BA%D0%B0%20master%22%20];repo:main%20-%3E%20production%20[%20label%20=%20%22%D0%92%D0%B5%D1%82%D0%BA%D0%B0%20master%22%20];})
<details> 
<summary>Исходный код схемы</summary>

 digraph scheme {
	{
		node 	   [shape = rectangle];
		repo 	   [shape = plaintext label=<
 <TABLE BORDER="0" CELLBORDER="1" CELLSPACING="0">
  <TR>
    <TD colspan="3" port="main">Git-репозиторий</TD>
  </TR>
  <TR>
    <td port="content">Контент</td>
    <td>Админка</td>
    <td port="layout">Верстка</td>
  </TR>
 </TABLE>>];
		cms        [label = "CMS - forestry.io"]
		production [label =<Сервер svezhyvecer.by <br/> Хостинг Netlify>]
	}
	rankdir=LR;
	size="10,5"

	cms -> repo:content  [ label = "Ветка master" ];
	repo:main -> production [ label = "Ветка master" ];
 }

</details>

Выкатка на продакшен происходит путем пуша изменений в ветку master. Далее отрабатывается CI/CD сценарий.

## Агульныя манітор тэх групы:
1. Слэк - працоўная камунікацыя
2. Гітхаб - фармулёўка задач, трэкінг і маніторынг прагэрсу
3. Тэлеграм - дляузаемадзеяння са знешнім светам і супер-мега шглабальныя рэсы (напрклад рэалкі)

## Хто хоча далучыцца да працы каманды, калі ласка чытайце 
1. [уводную старонку](https://github.com/konstbel/landing/blob/master/README.md)
2. а пасля запоўніць [анкету](https://docs.google.com/forms/d/1Lk2ICzvpkfkLs5X4NjGyp-1dybqPNTKW3WcT9emizw0/edit) 
3. заўважым, што працаваць дыстанцына толькі праз гітхаб і ішус =мы вітаем. Для гэтага можна прапусціць пункт 2