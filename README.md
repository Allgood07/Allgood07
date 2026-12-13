# Владислав Гордиенко

**Senior SDET / hands-on QA Automation Lead**

Пишу автотесты и помогаю команде решать, какие сбои блокируют выпуск.

- С командой сократил регресс двух B2B-продуктов **с 2–3 недель до 4–5 дней**.
- Обучил шестерых коллег: теперь они **самостоятельно пишут автотесты**.

[Сайт резюме](https://nife07.free.site.pro/)

## Избранные учебные проекты

### Почему не принял зелёные тесты

Тесты проходили, даже когда гость видел черновик V2 рядом с опубликованной V1. Усиленные проверки упали на контрольной копии.

[Локальное контрольное падение](https://github.com/Allgood07/publisher-qa-lab/blob/73a5560/docs/draft-conflict.md#локальная-приёмка) · [E2E-spec конфликта](https://github.com/Allgood07/publisher-qa-lab/blob/93ce1d3/tests/e2e/draft-conflict.spec.ts) · [Штатный CI](https://github.com/Allgood07/publisher-qa-lab/actions/runs/45813147954)

### Почему “Поручение принято” недостаточно

Сервер сохранил поручение, но ответ потерялся. Сотрудник вернулся в приложение и нажал “Повторить”. И в штатном режиме, и при дефекте экран показал “Поручение принято”. Appium проверил действия сотрудника, а Playwright через API обнаружил разницу: в штатном режиме осталась одна задача, при дефекте появились две.

Сценарий с повторной отправкой проверен на Android-эмуляторе и iPhone Simulator. Android — в GitHub Actions, iOS — локально через XCUITest.

[Видео · 29 с](https://github.com/Allgood07/playwright-appium-mobile-qa-lab/blob/c53d6ed3609cd4f55f48102d2f55370c4115f269/docs/demo/assignment-retry.mp4?raw=true) · [E2E-spec](https://github.com/Allgood07/playwright-appium-mobile-qa-lab/blob/c53d6ed3609cd4f55f48102d2f55370c4115f269/tests/assignment-retry.spec.ts) · [Android CI в main](https://github.com/Allgood07/playwright-appium-mobile-qa-lab/actions/runs/49100881206) · [Результаты iOS](https://github.com/Allgood07/playwright-appium-mobile-qa-lab/blob/22cee30ae3d688f7ebbb79ecf0b12f404a504c48/ios/evidence/assignment-retry.json)

### Почему `PONG` недостаточно

После замены контейнера Valkey проверяю точное значение ключа: с пустым томом есть `PONG`, но `GET` не находит ключ. Это не восстановление диска из бэкапа.

[Код проверки данных](https://github.com/Allgood07/infra-recovery-lab/blob/8cc120b/verify.ts) · [CI с исходным и пустым томами](https://github.com/Allgood07/infra-recovery-lab/actions/runs/45891312824)

### Почему не подтвердил 800 чтений/с с публикациями

Без публикаций прошли 3 из 3 локальных пятиминутных прогонов; с ними — 2 из 3: в одном k6 зарегистрировал пропуски. Это не SLA.

[Итог локальной серии](https://github.com/Allgood07/publisher-perf-lab/blob/2ab9bdd/reports/publisher-k6-final.md#решение)

Дополнительно: [оценка AI Reviewer на статических задачах](https://github.com/Allgood07/publisher-qa-lab/blob/ec1b5ce/reports/reviewer-eval-423a2b5.md).
