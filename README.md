# 🎨 QwizThemes — Публичный каталог тем для QwizМЭШ 5.0R+

Официальный открытый каталог тем сообщества для настольного приложения **[QwizМЭШ](https://github.com/idk1365/MESH)**.

Каждый пользователь может установить любую тему прямо из приложения (**Настройки → Темы и каталог**), а также создать собственную тему в **Конструкторе тем** или вручную и поделиться ею со всеми через Pull Request!

---

## 📦 Формат `.qwiztheme.json`

Темы описываются безопасным декларативным JSON-файлом формата `.qwiztheme.json` (без исполняемого кода):

```json
{
  "format": "qwiztheme",
  "schemaVersion": 1,
  "id": "my-cool-theme",
  "name": "My Cool Theme",
  "author": "your-github-nick",
  "version": "1.0.0",
  "description": "Короткое описание вашей темы",
  "tags": ["dark", "neon"],
  "mode": "dark",
  "colors": {
    "bg1": "#120724",
    "bg2": "#06030f",
    "sidebar": "#140a26",
    "card": "#1e1038",
    "cardHover": "#2a174d",
    "border": "#582c8e",
    "borderHover": "#ec4899",
    "primary": "#ec4899",
    "primarySoft": "#f472b6",
    "accentBg": "#2b1246",
    "text": "#fdf2f8",
    "muted": "#c084fc",
    "divider": "#2c164a",
    "grade5": "#34d399",
    "grade4": "#38bdf8",
    "grade3": "#fbbf24",
    "grade2": "#fb7185",
    "replacedBg": "#fb923c"
  },
  "effects": {
    "glassBlur": 18,
    "cardRadius": 18,
    "cardOpacity": 0.78,
    "ambientGlow": true
  },
  "wallpaper": {
    "type": "none",
    "url": "",
    "opacity": 0.35,
    "playbackRate": 0.7
  }
}
```

---

## 🚀 Как опубликовать свою тему за 3 минуты

1. Откройте **QwizМЭШ → Настройки → Конструктор тем** (или скопируйте любой файл из `themes/`).
2. Настройте цвета, скругление карточек, размытие стекла (`glassBlur`) и при желании ссылку `https://...` на картинку/видео-фон.
3. Нажмите **«Экспорт `.qwiztheme.json`»** (имя файла должно совпадать с `id`, например `my-cool-theme.qwiztheme.json`).
4. Сделайте Fork этого репозитория:
   - Положите файл в `themes/<id>.qwiztheme.json`.
   - Добавьте запись о теме в `registry.json`.
5. Откройте **Pull Request** — GitHub Actions автоматически проверит схему, и после принятия тема сразу появится в каталоге у всех пользователей QwizМЭШ!
