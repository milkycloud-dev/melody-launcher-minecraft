<p align="center"><img src="assets/icon.png" width="128" height="128" alt="NoteBuns Launcher icon"></p>

<h1 align="center">NoteBuns Launcher</h1>

<p align="center">Official signed cross-platform releases for the NoteBuns Minecraft server launcher. Download, enter your nickname, click Launch - Java, modpack sync, and updates are handled automatically.</p>

<p align="center">
  <a href="https://github.com/milkycloud-dev/melody-launcher-minecraft/releases/latest"><img src="https://img.shields.io/github/v/release/milkycloud-dev/melody-launcher-minecraft" alt="Latest release"></a>
  <a href="https://github.com/milkycloud-dev/melody-launcher-minecraft/releases"><img src="https://img.shields.io/github/downloads/milkycloud-dev/melody-launcher-minecraft/total" alt="Downloads"></a>
  <a href="https://github.com/milkycloud-dev/melody-launcher-src"><img src="https://img.shields.io/badge/source-melody--launcher--src-24292f" alt="Source code"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Proprietary%20(All%20Rights%20Reserved)-red" alt="License: Proprietary (All Rights Reserved)"></a>
  <img src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-informational" alt="Platforms: Windows, macOS, Linux">
</p>

<p align="center"><a href="#english">English</a> | <a href="#русский">Русский</a></p>

---

<a id="english"></a>

## English

Official release distribution repository for **NoteBuns Launcher**. Source code (published strictly read-only for security inspection, All Rights Reserved), CI workflows, and security documentation live in **[melody-launcher-src](https://github.com/milkycloud-dev/melody-launcher-src)**.

**[Download the latest release](https://github.com/milkycloud-dev/melody-launcher-minecraft/releases/latest)**

### Highlights

- Private Eclipse Temurin Java runtime provisioned automatically
- Delta modpack updates download only changed files
- Keybinds, shaders, resource packs, and mod configs survive updates
- Signed Ed25519 self-updates and manifests (tampered files are rejected)
- Automatic RAM tuning and one-click game directory relocation between drives
- Native builds for Windows, macOS (Apple Silicon & Intel), and Linux (AppImage)

### Installation

- **Windows**: download `.exe` and run it. A desktop shortcut is created automatically. If SmartScreen appears on a new release, click **More info -> Run anyway**.
- **macOS**: download `.dmg`, drag **NoteBuns** to **Applications**, and on first launch right-click **Open** (or run `xattr -cr /Applications/NoteBuns.app`).
- **Linux**: make the `.AppImage` executable (`chmod +x NoteBuns-x86_64.AppImage`) and run it (or pass `--appimage-extract-and-run` if FUSE is not installed).

### Support & Links

- Source code & issues: [github.com/milkycloud-dev/melody-launcher-src](https://github.com/milkycloud-dev/melody-launcher-src)
- Homepage: [notebuns.inflexus.world](https://notebuns.inflexus.world)
- Community: [Telegram](https://t.me/notebuns_minecraft) · [Discord](https://discord.gg/KZhbk2UeQz)

---

<a id="русский"></a>

## Русский

Официальный лаунчер сервера **NoteBuns**. Скачал, ввёл ник, нажал «Запустить» - остальное лаунчер сделает сам. Исходный код (опубликован исключительно для чтения и аудита безопасности, Все права защищены) и документация находятся в **[melody-launcher-src](https://github.com/milkycloud-dev/melody-launcher-src)**.

**[Скачать последнюю версию](https://github.com/milkycloud-dev/melody-launcher-minecraft/releases/latest)**

### Что умеет

- Java уже внутри, ставить ничего не нужно
- При обновлении скачивается только то, что изменилось
- Бинды, шейдеры и ресурспаки остаются на месте
- Настройки модов (Voice Chat, эмодзи и других) переживают обновление сборки
- Лаунчер обновляется сам, без консольных окон
- Объём памяти подбирается под вашу систему
- Папку игры можно перенести на другой диск без потери файлов
- Есть защита от читерских текстур (карантин сторонних ресурспаков)
- Обновления подписаны Ed25519, подменить их нельзя
- Работает на Windows, macOS и Linux

### Установка

#### Windows

Скачайте `.exe` и запустите. Ярлык появится на рабочем столе.

<details>
<summary><b>Появилось окно «Windows защитила ваш компьютер» (SmartScreen)</b></summary>

<br>

Так бывает у новых программ, которые Windows видит впервые: у них ещё нет «репутации» по числу загрузок. Это не значит, что с файлом что-то не так.

**Что сделать:**

1. В окне SmartScreen нажмите **«Подробнее»**
2. Нажмите **«Выполнить в любом случае»**

Если антивирус удалил файл, добавьте его в исключения и скачайте заново. Каждый файл релиза подписан: обновления лаунчер ставит только после проверки подписи.

</details>

#### macOS

1. Скачайте `.dmg`, откройте и перетащите **NoteBuns** в **Программы**
2. **Первый запуск:** нажмите на приложение **правой кнопкой** (или Control + клик), выберите **«Открыть»** и в диалоге ещё раз **«Открыть»**

<details>
<summary><b>«Приложение повреждено» или «не удалось проверить разработчика»</b></summary>

<br>

Откройте **Системные настройки > Конфиденциальность и безопасность** и пролистайте вниз. Там будет строка про NoteBuns и кнопка **«Всё равно открыть»**.

Если не помогло, откройте Терминал и выполните:

```bash
xattr -cr /Applications/NoteBuns.app
```

</details>

#### Linux

Скачайте `.AppImage`, разрешите запуск и стартуйте:

```bash
chmod +x NoteBuns-x86_64.AppImage
./NoteBuns-x86_64.AppImage
```

<details>
<summary><b>AppImage не запускается</b></summary>

<br>

Чаще всего не хватает FUSE. На Ubuntu и Debian:

```bash
sudo apt install libfuse2
```

Либо запустите без FUSE:

```bash
./NoteBuns-x86_64.AppImage --appimage-extract-and-run
```

</details>

### Что-то пошло не так

- **Игра не запускается.** Откройте «Настройки» и проверьте выделенную память, для сборки нужно от 5 ГБ.
- **Игра вылетает или ведёт себя странно.** В настройках нажмите «Проверить целостность»: лаунчер сверит файлы с сервером и докачает испорченные.
- **Мало места на диске.** В настройках можно перенести папку игры на другой диск.
- **Не заходит на сервер.** Проверьте, что лаунчер обновился до последней версии.

Если не помогло, пишите в **[Telegram](https://t.me/notebuns_minecraft)** или **[Discord](https://discord.gg/KZhbk2UeQz)**.

### Список изменений

Открывается **прямо в лаунчере** кнопкой «Список изменений» под номером версии, а также в [CHANGELOG.md](https://github.com/milkycloud-dev/melody-launcher-src/blob/main/CHANGELOG.md).

<sub>Исходный код: [melody-launcher-src](https://github.com/milkycloud-dev/melody-launcher-src) · Разработка: MilkyDev · [Telegram](https://t.me/milkydev)</sub>
