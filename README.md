# Ashuuya 2.0 — Material 3 Expressive theme for Shikimori RIP

Тема оформления для Shikimori RIP. Базой остаются Citrus, Monocolor и Cosmo, а поверх них работает слой **Material 3 Expressive**: тёмная палитра, крупные скругления, вытянутые кнопки, тональные поверхности и списки по спецификации M3.

## Что означают компоненты

- **Material 3 Expressive** — слой оформления 2.0: цветовые роли, форма, типографика, списки, карточки, кнопки, поля и модальные окна.
- **Citrus** — базовый дизайн профиля и боковых списков (`prof_form_citrus`).
- **Monocolor** — оформление списков и связанные монохромные элементы (`q02_monocolor_citrus_list`).
- **Cosmo** — дополнительные компоненты Cosmo, включая панель быстрого доступа и слайдеры профиля.
- **RIP adaptation** — адаптации для Shikimori RIP.

## Установка

1. Откройте Shikimori RIP и найдите поле пользовательского CSS в настройках профиля.
2. Скопируйте туда строку ниже целиком, одной строкой:

```css
@import url("https://raw.githubusercontent.com/ashuuya/ashuuya-shikimori-theme/v1.2.5/ashuuya-shikimori-theme.css");
```

3. Сохраните настройки и обновите страницу.
4. Если оформление не изменилось, обновите страницу с очисткой кэша: `Ctrl+Shift+R` (Windows/Linux) или `Cmd+Shift+R` (macOS).
5. Проверьте профиль на широком и на мобильном экране.

Импортируемый CSS загружается Shikimori и встраивается в пользовательский стиль. `@import` сокращает текст в поле настроек, но сам CSS остаётся того же размера и кэшируется сайтом.

## Файлы

- `ashuuya-shikimori-theme.css` — единственный файл, который нужно подключать. Содержит полную тему вместе с адаптацией под RIP; отдельный модуль не требуется.

Не подключайте к теме посторонние фрагменты и не вставляйте её содержимое повторно вторым `@import`.

## Своё оформление

Тема собрана так, что её можно перекрасить и заменить картинки, не редактируя файл. Добавьте в поле пользовательского CSS **после** строки `@import` только нужные строки:

```css
html:root {
  --ash-font: "Inter", sans-serif;
  --ash-logo: url("https://example.com/my-logo.png");
  --ash-bg-image: url("https://example.com/my-background.jpg");
  --ash-ach-bg: url("https://example.com/achievements.jpg");
  --ash-density: 0.8;
  --ash-nav-position: sticky;
}
```

| Переменная | За что отвечает | По умолчанию |
|---|---|---|
| `--ash-font` | шрифт всей темы | `"Comfortaa", sans-serif` |
| `--ash-logo` | картинка логотипа в верхнем меню | логотип Shikimori RIP |
| `--ash-bg-image` | фон страницы | фон темы |
| `--ash-ach-bg` | фон раздела достижений | фон темы |
| `--ash-density` | плотность: меньше 1 — компактнее отступы между карточками и строками списков | `1` |
| `--ash-nav-position` | `relative` — меню уезжает при прокрутке, `sticky` — остаётся сверху | `relative` |

Если не указывать переменные вообще, тема выглядит так, как задумана: значения по умолчанию уже подставлены.

### Палитра Material 3 Expressive

По умолчанию включена тёмная палитра Caelestia. Цветовые роли можно заменить своими — добавьте нужные переменные в тот же блок `html:root` после `@import`:

```css
html:root {
  --md-sys-color-primary: #b5c7ed;
  --md-sys-color-on-primary: #2f4060;
  --md-sys-color-primary-container: #415373;
  --md-sys-color-on-primary-container: #d8e3ff;
  --md-sys-color-secondary: #bec6dc;
  --md-sys-color-on-secondary: #384052;
  --md-sys-color-secondary-container: #333c4d;
  --md-sys-color-on-secondary-container: #b7bfd5;
  --md-sys-color-tertiary: #ecdcff;
  --md-sys-color-on-tertiary: #5a4a73;
  --md-sys-color-tertiary-container: #e0ccfd;
  --md-sys-color-on-tertiary-container: #51426a;
  --md-sys-color-error: #fa746f;
  --md-sys-color-on-error: #490006;
  --md-sys-color-error-container: #871f21;
  --md-sys-color-on-error-container: #ff9993;
  --md-sys-color-surface: #020305;
  --md-sys-color-surface-container-lowest: #000000;
  --md-sys-color-surface-container-low: #030407;
  --md-sys-color-surface-container: #05070a;
  --md-sys-color-surface-container-high: #07090d;
  --md-sys-color-surface-container-highest: #090b0f;
  --md-sys-color-on-surface: #e3e5ef;
  --md-sys-color-on-surface-variant: #a8abb5;
  --md-sys-color-outline: #72757e;
  --md-sys-color-outline-variant: #454850;
}
```

Остальные роли M3 (`--md-sys-color-*`), формы (`--md-sys-shape-corner-*`), движения (`--md-sys-motion-*`) и возвышения (`--md-sys-elevation-level*`) заданы там же в разделе 13 файла темы. Браузерная тема Zen и палитра Caelestia не передают свои токены в обычный CSS сайта, поэтому готовую системную палитру нужно вставить вручную, как в примере выше.

Плотность меняет только вертикальные отступы. Сколько карточек в ряду и сколько избранного показывать в профиле — это настройки самого сайта, тема их не переопределяет. Закрепление меню по умолчанию выключено: включите его через `--ash-nav-position: sticky`.

`--ash-density` — экспериментальная настройка: на части страниц отступы могут не измениться или выглядеть иначе. Значение по умолчанию `1` ничего не меняет.

## Обновления

Строка выше закреплена на теге `v1.2.5`, поэтому стиль не изменится неожиданно: изменения в ветке `main` не затрагивают уже установленную версию. Чтобы перейти на новую версию, замените `v1.2.5` в адресе на имя свежего тега из раздела Releases этого репозитория и сохраните настройки. Если оформление осталось прежним, обновите страницу с очисткой кэша: `Ctrl+Shift+R` (Windows/Linux) или `Cmd+Shift+R` (macOS).

## Важные замечания

- Тема подключается только через `@import`; копировать её содержимое в поле настроек вручную не нужно.
- В теме остаются внешние ссылки на шрифты и декоративные изображения. Эти ресурсы не хранятся в репозитории и загружаются с внешних адресов.
- Лицензия намеренно не выбрана: перед распространением или изменением темы учитывайте права на сторонние фрагменты и внешние ресурсы.
- После установки отдельно проверьте расположение блока переключателей списков (`.b-list_switchers`) — на некоторых разрешениях он может требовать подстройки.
