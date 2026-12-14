# Ё Конструктор Pro · бета 41

[Открыть тестовую версию в браузере](https://keppochka-nwr.github.io/shkaf-konstruktor/beta/studio/?mode=ceramic)

Ветка `beta` содержит готовую сборку для запуска на компьютере. Внутри редактора откройте меню **Pro → Новое изделие из панелей**. Чтобы продолжить работу над своим проектом на другом компьютере, сохраните его в JSON и перенесите файл отдельно.

## Локальный запуск

Скачайте [ZIP с этой веткой](https://github.com/keppochka-NWR/shkaf-konstruktor/archive/refs/heads/beta.zip) и распакуйте архив или получите ветку через Git.

```sh
git clone --single-branch --branch beta https://github.com/keppochka-NWR/shkaf-konstruktor.git
```

В папке с `index.html` запустите локальный сервер, например через Python 3.

**Windows**

```powershell
py -3 -m http.server 18429 --bind 127.0.0.1
```

**macOS и Linux**

```sh
python3 -m http.server 18429 --bind 127.0.0.1
```

[Перейти в локальный редактор](http://127.0.0.1:18429/?mode=ceramic). Закрыть сервер можно сочетанием Ctrl+C в терминале.

Готовая сборка использует модули браузера и WebAssembly. Для загрузки этих файлов нужен HTTP-сервер. Устанавливать зависимости Node.js не требуется.
