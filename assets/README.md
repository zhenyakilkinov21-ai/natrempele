# assets — что здесь лежит

Все семь скринов уже распакованы из вложений и лежат на месте, сайт подхватывает их сам.

| файл | что это | откуда |
|---|---|---|
| `avatar.jpg` | аватар чата: крест в шапке, «2026—2027» | pasted-image-2 |
| `group-info.png` | карточка чата «На тремпеле», 796 members | pasted-image-1 |
| `members-1.png` | список участников, часть 1 | pasted-image-3 |
| `members-2.png` | список участников, часть 2 | pasted-image-4 |
| `winlocker.jpg` | зелёный экран «Windows заблокирован!» | pasted-image-5 |
| `maxon.png` | профиль Максона, @devil87279 | pasted-image-6 |
| `zero.png` | профиль Zero, @NooMeta / @umvd8 | второй pasted-image-6 |

Менять имена можно, но тогда правь `src="assets/..."` в `index.html`.

## ссылка на чат

В конце `index.html`:

```js
const TG_INVITE = 'https://t.me/na_trempele';
```

Замени на реальную инвайт-ссылку (`https://t.me/+xxxxxxxx`) — подставится во все кнопки сразу.
