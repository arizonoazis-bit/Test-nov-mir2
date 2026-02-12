# Инструкция по публикации на GitHub

## Шаг 1: Создание репозитория

1. Перейдите на [GitHub](https://github.com)
2. Нажмите **New repository**
3. Заполните:
   - **Repository name**: `quiz-creator` (или любое другое имя)
   - **Description**: "Интерактивный тест для определения роли в игровом проекте"
   - Выберите **Public**
   - ✅ Add a README file — **НЕ** отмечайте (у нас уже есть)
   - ✅ Add .gitignore — **НЕ** отмечайте (у нас уже есть)
   - ✅ Choose a license — **НЕ** отмечайте (у нас уже есть MIT)
4. Нажмите **Create repository**

## Шаг 2: Загрузка файлов

### Вариант A: Через веб-интерфейс GitHub

1. На странице нового репозитория нажмите **uploading an existing file**
2. Перетащите все файлы:
   - `index.html`
   - `README.md`
   - `LICENSE`
   - `CONTRIBUTING.md`
   - `.gitignore`
   - `.github/workflows/deploy.yml`
3. Добавьте commit message: `Initial commit`
4. Нажмите **Commit changes**

### Вариант B: Через командную строку (рекомендуется)

```bash
# Инициализируйте git в папке с файлами
cd путь/к/вашей/папке
git init

# Добавьте все файлы
git add .

# Создайте первый коммит
git commit -m "Initial commit: добавлен тест с документацией"

# Подключите удаленный репозиторий
git remote add origin https://github.com/ваш-username/quiz-creator.git

# Переименуйте ветку в main (если нужно)
git branch -M main

# Загрузите на GitHub
git push -u origin main
```

## Шаг 3: Настройка GitHub Pages

1. Перейдите в **Settings** репозитория
2. В меню слева выберите **Pages**
3. В разделе **Source** выберите:
   - Source: **GitHub Actions**
4. Сохраните

Подождите 1-2 минуты — сайт автоматически опубликуется!

## Шаг 4: Проверка

Ваш тест будет доступен по адресу:
```
https://ваш-username.github.io/quiz-creator/
```

## Обновление сайта

При каждом push в ветку `main` сайт будет автоматически обновляться.

```bash
# Внесите изменения в файлы
# Затем:
git add .
git commit -m "Update: описание изменений"
git push
```

## Структура файлов в репозитории

```
quiz-creator/
├── .github/
│   └── workflows/
│       └── deploy.yml          # Автоматическая публикация
├── index.html                  # Главная страница теста
├── README.md                   # Описание проекта
├── LICENSE                     # Лицензия MIT
├── CONTRIBUTING.md             # Руководство для контрибьюторов
├── .gitignore                  # Игнорируемые файлы
└── SETUP_GUIDE.md             # Эта инструкция
```

## Полезные команды Git

```bash
# Проверить статус
git status

# Посмотреть историю коммитов
git log --oneline

# Создать новую ветку
git checkout -b feature/new-feature

# Вернуться на main
git checkout main

# Обновить локальную копию
git pull
```

## Настройка Social Preview (опционально)

1. Создайте скриншот теста (1200x630px)
2. Settings → Options → Social Preview
3. Загрузите изображение

## Что дальше?

- Добавьте бейдж статуса в README: [![Deploy](https://github.com/username/repo/actions/workflows/deploy.yml/badge.svg)](https://github.com/username/repo/actions/workflows/deploy.yml)
- Продвигайте проект в соцсетях
- Собирайте обратную связь через Issues
- Принимайте Pull Requests от сообщества

---

**Готово!** 🎉 Ваш тест теперь доступен всему миру!
