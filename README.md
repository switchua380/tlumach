# Тлумач (Tlumach)

Безкоштовна програма для перекладу Unity-ігор: пошук і редагування текстів в асетах, заміна шрифтів TextMeshPro
та атласів або створення нових, вбудовування перекладу в гру і створення архіву з готовим перекладом для розповсюдження.

Сайт: https://tlumach.netlify.app · Discord: https://discord.gg/VUX3EDNsHr

## Завантажити

Готова програма — на сторінці [Releases](https://github.com/switchua380/tlumach/releases/latest): завантажте
`Tlumach-<версія>.zip`, розпакуйте й запустіть `Tlumach.exe`.
Потрібні Windows 10/11 (64-біт) і [.NET Runtime 8](https://dotnet.microsoft.com/download/dotnet/8.0) x64 або новіший.
Покрокова інструкція — `README_UA.txt` в архіві.

Помилки й ідеї: [Issues](https://github.com/switchua380/tlumach/issues) або Discord.

## Як зроблено

Тлумач — це «вайбкодинг»: програму зроблено **людиною разом із ШІ-асистентом (Claude від Anthropic)**.

Якщо знайдете помилку чи схожість із чужим кодом, напишіть нам у Discord або створіть [issue](https://github.com/switchua380/tlumach/issues).

## Ліцензія

- **Код:** GNU General Public License v3.0 (`LICENSE`). Можна користуватися, вивчати, змінювати й поширювати,
  але змінені версії теж мають бути під GPL-3.0 і з відкритим кодом.
- **Назва й бренд:** «Тлумач» / «Tlumach», знак «Ї» та іконки під GPL не підпадають, див. `TRADEMARKS.md`.
  Форк має мати іншу назву й іконку.
- **Сторонні компоненти:** MIT (AssetsTools.NET, Cpp2IL, Mono.Cecil, AssetRipper.Primitives) та OFL (шрифт Fixel),
  див. `THIRD_PARTY_NOTICES.txt`.
- **Ігри:** у репозиторії немає файлів жодної гри. Програма змінює лише файли, які вже є в користувача.
  Публікуючи архів перекладу, дотримуйтеся ліцензії гри й прав її розробника.

Тлумач не пов'язаний з Unity Technologies. Unity і TextMeshPro — торговельні марки Unity Technologies.

## Структура

- `Launcher/` — основна програма (.NET 8, C#), інтерфейс у `Launcher/www/`
- `TMPFontReplacer/` — створення SDF-атласу з TTF і вбудовування TMP-шрифту
- `exe/` — збирання `Tlumach.exe` (стандартний .NET apphost)
- `lib/` — сторонні бібліотеки (MIT), див. `THIRD_PARTY_NOTICES.txt`
- `tools/` — генератор `tmp_schemas.txt` (лише для розробки)
- `packaging/` — файли, що додаються в архів релізу (інструкція, .bat, текст релізу)

## Збірка

```
cd Launcher
dotnet build -c Release -o out
```

Запуск для розробки:

```
dotnet out/TranslationLauncher.dll --port 47200 --token TEST --no-browser --stay
```

Після цього відкрийте в браузері адресу `http://127.0.0.1:47200/?t=TEST`. Вона працює лише на вашому комп'ютері
і лише поки запущена команда вище (це локальний сервер програми, а не сайт в інтернеті).

Детальніше про архітектуру й пакування — у `CLAUDE.md` (це робочі нотатки, за якими ШІ-асистент веде проєкт).
