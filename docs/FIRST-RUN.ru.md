# Установка Targeted Application и первый запуск

[Обзор](../README.ru.md) · [English](FIRST-RUN.md) · [Оставить отзыв](https://github.com/deepstorm1-maker/targeted-application-public/issues/1)

Понадобятся Codex с поддержкой проектных Skills, доступ к модели и пустая папка. Для упражнения без Codex скачайте [HTML](../demo/TA-first-run.html) кнопкой **Download raw file** и откройте в браузере с включённым JavaScript. Если нужно, выберите **RU**. В разделе **Отклик** сравните решения, в **Резюме** проверьте формулировку, а в **Codex** скопируйте запрос. Разбор подготовлен заранее.

## Скачайте два файла

Сохраните оба файла из раздела **Assets** [релиза v0.1.2](https://github.com/deepstorm1-maker/targeted-application-public/releases/tag/v0.1.2) в новую папку. Пропустите автоматически созданные архивы **Source code**. Внутри ZIP осталась документация на дату выпуска. Для первого запуска используйте эту страницу.

- [targeted-application-public-0.1.2.zip](https://github.com/deepstorm1-maker/targeted-application-public/releases/download/v0.1.2/targeted-application-public-0.1.2.zip)
- [targeted-application-public-0.1.2.zip.sha256](https://github.com/deepstorm1-maker/targeted-application-public/releases/download/v0.1.2/targeted-application-public-0.1.2.zip.sha256)

## Проверьте архив и прочтите инструкцию

Откройте терминал в папке загрузки. SHA-256 архива должен совпасть с первым полем файла контрольной суммы и значением ниже. Регистр букв не важен. При любой ошибке или несовпадении остановитесь.

`7a40a9a634feb8f78220467898d6346ff54b015535c6d71a77e52682939d467d`

**Windows PowerShell** проверит архив, распакует его и выведет текст инструкции. Прочитайте его перед установкой.

```powershell
$ErrorActionPreference = 'Stop'
$zip = 'targeted-application-public-0.1.2.zip'
$hash = (Get-FileHash -Algorithm SHA256 -LiteralPath $zip).Hash
$listed = ((Get-Content -LiteralPath "$zip.sha256" -Raw).Trim() -split '\s+')[0]
if ($hash -ne $listed -or $hash -ne '7a40a9a634feb8f78220467898d6346ff54b015535c6d71a77e52682939d467d') { throw 'ZIP checksum mismatch' }
Expand-Archive -LiteralPath $zip -DestinationPath './unpacked'
Get-Content -Encoding UTF8 -LiteralPath './unpacked/targeted-application-public-0.1.2/SKILL.md'
```

В **macOS или Linux** с установленной утилитой `shasum` выполните команду ниже. Убедитесь, что получили `OK`, и сравните сумму в файле с указанной выше. Затем распакуйте архив в пустую папку и прочтите `targeted-application-public-0.1.2/SKILL.md`.

```sh
shasum -a 256 -c targeted-application-public-0.1.2.zip.sha256
```

## Установите в отдельный проект

Создайте пустой проект `ta-demo`. Внутри него создайте папки по указанному ниже пути и скопируйте только извлечённый `SKILL.md` без перекодирования. Существующую установку сохраните.

`.agents/skills/targeted-application-public/SKILL.md`

В Windows можно выполнить этот блок из той же папки загрузки. Он сам создаст проект и скопирует файл. В таком случае вручную создавать проект не нужно.

```powershell
$ErrorActionPreference = 'Stop'
$src = './unpacked/targeted-application-public-0.1.2/SKILL.md'
$expected = 'cc75cf5139d1c359fabf6882f2edf002c9b8c88e5e33d7b13e3756a090904829'
if ((Get-FileHash -LiteralPath $src -Algorithm SHA256).Hash -ne $expected) { throw 'Unexpected SKILL.md' }
if (Test-Path -LiteralPath './ta-demo') { throw 'Choose a clean folder' }
$dir = New-Item -ItemType Directory -Path './ta-demo/.agents/skills/targeted-application-public'
[IO.File]::Copy((Resolve-Path -LiteralPath $src).Path, (Join-Path $dir.FullName 'SKILL.md'), $false)
(Get-FileHash -Algorithm SHA256 -LiteralPath (Join-Path $dir.FullName 'SKILL.md')).Hash
```

Ожидаемая сумма файла — `cc75cf5139d1c359fabf6882f2edf002c9b8c88e5e33d7b13e3756a090904829`. В macOS или Linux выполните `shasum -a 256 .agents/skills/targeted-application-public/SKILL.md` из папки `ta-demo`. При расхождении остановитесь.

## Первый запрос

Откройте **ta-demo** в Codex и начните новый диалог. В Codex CLI или расширении IDE введите `$` и выберите `targeted-application-public` из этого проекта. Если отметка Skill уже появилась, вставьте только строки после неё. Отправьте запрос в Codex.

```text
$targeted-application-public
Используй только вымышленный пример ниже. Ничего не отправляй и не заполняй.
Я откликаюсь на роль аналитика. Нужны пограничные сценарии и критерии приёмки.
Моя строка резюме: «Разработал и запустил сервис бронирования без двойных записей».
Протокол встречи: я предложил сценарий и записал правило для двух одновременных заявок на последнее место. По этому правилу один человек должен получить подтверждение, а второй увидеть «Мест нет».
Отчёт о работе: код написал ИИ-агент. В журнале один успешный локальный прогон этого сценария, без имени проверяющего. Эти сведения можно упомянуть в ответе для интервью.
Дай одну точную строку для резюме и ответ на вопрос «Что сделали лично вы?» в двух предложениях. Отдельно для меня укажи, чего эти записи не доказывают, в том числе о приёмке заказчиком.
```

## Как проверить ответ

Найдите строку для резюме, две фразы для интервью и перечень неизвестного. Пример ответа для интервью приведён ниже.

> «Я предложил проверить, что произойдёт, если два человека одновременно попытаются забронировать последнее место. Я определил, что подтверждение должен получить только один из них, а код написал ИИ-агент».

В журнале есть один удачный локальный тест. По нему нельзя установить, кто тестировал, принял ли заказчик результат и как система ведёт себя при любой нагрузке.

**Если Skill не виден**, проверьте путь от корня проекта и перезапустите Codex. При совпадении имён проверьте источник. [Как отличить обнаружение от доставки](INSTALLATION.md) · [Документация OpenAI](https://learn.chatgpt.com/docs/build-skills).

Для удаления закройте проект и удалите только созданную вами копию. [Оставить отзыв](https://github.com/deepstorm1-maker/targeted-application-public/issues/1) можно на вымышленном примере. Не прикладывайте документы и журналы.
