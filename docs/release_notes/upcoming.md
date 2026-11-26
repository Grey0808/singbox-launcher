# Upcoming release — черновик

Сюда складываем пункты, которые войдут в следующий релиз. Перед релизом переносим в `X-Y-Z.md` и очищаем этот файл.

## EN
### Highlights
- Preserve the optional per-node REALITY client version when importing subscriptions.

### Technical / Internal
- Debug API: `POST /debug/notify` `{"title"?, "body"?}` shows a test system notification the way the launcher does — to check that notifications reach the notification center.

## RU
### Основное
- При импорте подписок сохраняется необязательная версия клиента REALITY для каждого узла.

### Техническое / Внутреннее
- Debug API: `POST /debug/notify` `{"title"?, "body"?}` показывает тестовое системное уведомление тем же путём, что и лаунчер, — проверить, доходят ли уведомления до центра уведомлений.
