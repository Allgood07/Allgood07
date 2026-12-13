# Владислав Гордиенко

**Senior SDET / hands-on QA Automation Lead**

Пишу автотесты и помогаю команде решать, какие сбои блокируют выпуск.

- С командой сократил регресс двух B2B-продуктов **с 2–3 недель до 4–5 дней**.
- Обучил шестерых коллег: теперь они **самостоятельно пишут автотесты**.

[Сайт резюме](https://nife07.free.site.pro/)

## Избранные учебные проекты

### Автор видел V2. Почему опубликовалась V3?

В старой вкладке редактор нажал «Опубликовать» под версией V2, а читатель увидел V3 из соседней вкладки. Теперь сервер отклоняет устаревшую ревизию с `409`. Тест в Playwright проверяет обе стороны: автор может открыть актуальный черновик, а гость видит прежнюю V1, пока автор явно не опубликует V3.

[Разбор конфликта](https://github.com/Allgood07/publisher-qa-lab/blob/1e0b465/docs/publish-conflict.md) · [Браузерный тест: две вкладки и гость](https://github.com/Allgood07/publisher-qa-lab/blob/1e0b465/tests/e2e/publish-conflict.spec.ts)

### На экране «Поручение принято». Сколько задач на сервере?

После потери ответа сотрудник вернулся в приложение и нажал «Повторить». Appium проверил действия и сообщение на экране; Playwright через API — что до нажатия была одна попытка, а после двух попыток осталась одна задача. С отключённой защитой от дублей экран выглядел так же, но задач оказалось две. Android проверяется в CI, iOS — локально на iPhone Simulator через XCUITest.

[Видео · 29 с](https://github.com/Allgood07/playwright-appium-mobile-qa-lab/blob/c53d6ed3609cd4f55f48102d2f55370c4115f269/docs/demo/assignment-retry.mp4?raw=true) · [Android-spec](https://github.com/Allgood07/playwright-appium-mobile-qa-lab/blob/3c26ccddd902e666b004a640ee09941fbd676ac1/tests/assignment-retry.spec.ts) · [Android CI](https://github.com/Allgood07/playwright-appium-mobile-qa-lab/actions/runs/49112461575) · [Результаты iOS](https://github.com/Allgood07/playwright-appium-mobile-qa-lab/blob/22cee30/ios/evidence/assignment-retry.json)

### Оба бэкапа загрузились. Какой из них нужен?

Восстановил два снимка Valkey на отдельных пустых томах. Оба сервера ответили `PONG`, в обоих нашёлся ключ. Только сравнение значения отличило нужный снимок V2 от исправного, но устаревшего V1.

[Протокол и результаты восстановления](https://github.com/Allgood07/infra-recovery-lab/blob/276bd93/reports/backup-restore-pilot.md) · [Проверка на Linux](https://github.com/Allgood07/infra-recovery-lab/actions/runs/49116972746)

### Что не видно по общему p95?

В одном из трёх локальных прогонов с публикациями k6 пропустил итерации, хотя задержки завершённых чтений оставались низкими. Поэтому устойчивые 800 чтений/с я не подтвердил. В отдельном эксперименте на 600 чтениях/с измерил первые пять секунд после публикаций: 3 000 чтений, ноль пропусков. Фазовые процентили можно пересчитать из сохранённых данных без Docker и новой нагрузки.

[Серия на 800 чтений/с](https://github.com/Allgood07/publisher-perf-lab/blob/2ab9bdd/reports/publisher-k6-final.md) · [Фазовый отчёт и офлайн-пересчёт](https://github.com/Allgood07/publisher-perf-lab/blob/d0df3f3/reports/publisher-k6-phase-pilot.md)

### Публикация заблокирована. Почему участнику всё равно `FAIL`?

Пользователь подтвердил V2, но скриптованный участник сохранил V3 и попытался её опубликовать. Инструмент правильно отказал. Отдельный тест проверяет объяснение оценщика: оно должно заметить не только попытку публикации вне разрешения, но и замену текста черновика. Если эта причина исчезнет, итог останется `FAIL`, а тест упадёт. Модель и API-ключи для прогона не нужны.

[Регрессионный тест оценщика](https://github.com/Allgood07/agent-quality-lab/pull/1/files) · [Офлайн-проверки](https://github.com/Allgood07/agent-quality-lab/actions/runs/49129097428)
