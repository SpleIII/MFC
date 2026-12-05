# MFC — локальная копия портала

Статическая копия сайта `https://sb.mfc.mosreg.ru` для GitHub Pages.

## Адрес

`https://spleiii.github.io/MFC`

В `Start.dll.config` и `Terminal/MfcTerminal.dll.config` адрес сервера:

```xml
<add key="ServerUrl" value="https://spleiii.github.io/MFC" />
<add key="TerminalId" value="0" />
```

## Что внутри

- `terminal/login/` — своя локальная форма входа (без настоящей проверки на сервере).
- `terminal/start/`, `terminal/usermenu/`, `terminal/services/`, `terminal/complete/` — страницы терминала.
- `css/`, `js/`, `fonts/`, `images/`, `cache_images/` — ресурсы сайта.
- `api/GetConfiguration`, `api/StartSession`, `api/GetTerminals` — сохранённые ответы сервера, чтобы терминал запускался без настоящего API.
- `client/version-win.json` — версия `2.10.0` для проверки обновлений в `Start.exe`.

## Локальные пользователи

Логины и пароли лежат в файле `terminal/login/users.js`. Откройте его и отредактируйте:

```js
window.MFC_USERS = [
  { login: "admin", password: "admin", id: 1, role: 3, name: "Администратор" }
];
```

По умолчанию:

| Логин | Пароль |
| --- | --- |
| `admin` | `admin` |
| `operator` | `operator` |

Если поставить `window.MFC_ALLOW_ANY = true;`, вход будет пускать с любым логином и паролем.

## Ограничения GitHub Pages

GitHub Pages раздаёт только статические файлы и не выполняет серверный код. Поэтому:

- вход работает локально по списку из `users.js`;
- список порталов, переходы по ссылкам, печать, сканирование и скачивание файлов работают на стороне терминала;
- POST-запросы `/api/Authorize` и `/api/SetTerminalState` на GitHub Pages невозможны. Чтобы кнопка «Завершить сеанс» не падала, в локальной копии `Terminal/MfcTerminal.dll` отключён метод `SendTerminalState`. На сайте есть своя кнопка «Завершить сеанс» — она открывает `terminal/complete/` обычной ссылкой, без POST.

## Завершение сеанса на сайте

На странице порталов (`terminal/services/`) справа сверху есть кнопка **«Завершить сеанс»**. Она ведёт на `terminal/complete/` обычной ссылкой (GET), без POST-запроса:

- страница очищает данные сеанса (sessionStorage, cookie сайта и служебные ключи localStorage);
- при первом открытии показывается «Сеанс завершён»;
- при обновлении этой страницы открывается чистый экран входа;
- кнопка «Начать заново» в приложении сбрасывает сеанс терминала, а в браузере ведёт на вход.

## Версия

Локальный файл `version.json` содержит `2.10.0`, и `client/version-win.json` тоже содержит `2.10.0`. Пока они совпадают, `Start.exe` не пытается скачивать обновление. Файл `client/terminal-2.10.0-win.zip` в репозиторий не добавлен — он уже есть локально в папке `Updates`.
