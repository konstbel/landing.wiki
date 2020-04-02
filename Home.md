## Агульная схема 

![Alt text](https://g.gravizo.com/source/custom_mark10?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Fkonstbel%2Flanding%2FHome.md)
<details> 
<summary></summary>
custom_mark10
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
custom_mark10
</details>

## Агульныя манітор тэх групы:
1. Слэк - працоўная камунікацыя
2. Гітхаб - фармулёўка задач, трэкінг і маніторынг прагэрсу
3. Тэлеграм - дляузаемадзеяння са знешнім светам і супер-мега шглабальныя рэсы (напрклад рэалкі)

## Хто хоча далучыцца да працы каманды, калі ласка чытайце 
1. [уводную старонку](https://github.com/konstbel/landing/blob/master/README.md)
2. а пасля запоўніць [анкету](https://docs.google.com/forms/d/1Lk2ICzvpkfkLs5X4NjGyp-1dybqPNTKW3WcT9emizw0/edit) 
3. заўважым, што працаваць дыстанцына толькі праз гітхаб і ішус =мы вітаем. Для гэтага можна прапусціць пункт 2