# Настройка ключа подписи DonbassGaz

Подписывающий ключ нужен для выпуска обновлений Android с тем же цифровым сертификатом. **Не публикуйте файл ключа и не отправляйте пароли в чаты.** Если потерять ключ, обновлять уже установленные копии приложения тем же способом будет нельзя.

## 1. Создать ключ на компьютере с JDK

Откройте терминал в отдельной папке и выполните:

```bash
keytool -genkeypair -v -keystore donbassgaz-release.jks -alias donbassgaz -keyalg RSA -keysize 4096 -validity 10000
```

Придумайте длинные уникальные пароли. Запомните пароль хранилища и пароль ключа, а также ответы на вопросы keytool. Для alias используйте точно `donbassgaz`.

## 2. Получить строку Base64

Windows PowerShell:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$PWD/donbassgaz-release.jks")) | Set-Clipboard
```

Linux:

```bash
base64 -w 0 donbassgaz-release.jks
```

macOS:

```bash
base64 -i donbassgaz-release.jks
```

Скопируйте всю строку Base64. Не загружайте сам файл ключа в публичный репозиторий.

## 3. Добавить четыре GitHub Actions secrets

Откройте:
https://github.com/ryhffhujjgg-web/DonbassGaz/settings/secrets/actions

Создайте четыре **Repository secrets**:

| Имя секрета | Значение |
|---|---|
| `SIGNING_KEYSTORE_BASE64` | Полная строка Base64 из шага 2 |
| `SIGNING_KEYSTORE_PASSWORD` | Пароль хранилища из шага 1 |
| `SIGNING_KEY_ALIAS` | `donbassgaz` |
| `SIGNING_KEY_PASSWORD` | Пароль ключа из шага 1 |

Не вставляйте пароли в Issues, файлы репозитория или переписку.

## 4. Запустить выпуск

Откройте вкладку Actions:
https://github.com/ryhffhujjgg-web/DonbassGaz/actions

Выберите workflow **Build and publish signed Android release**, нажмите **Run workflow** и оставьте тег `v1.1.0`. Успешный запуск проверит подпись APK, посчитает SHA-256, загрузит APK и контрольную сумму в GitHub Release.

## 5. Хранение ключа

Сохраните `donbassgaz-release.jks` и пароли в двух защищённых резервных местах. Не меняйте ключ для последующих обновлений приложения.
