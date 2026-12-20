# Личный сайт на Quarto

About, публикации и математический блог. Формулы LaTeX отображаются через
MathJax; поддерживаются теоремы, доказательства и ссылки на формулы.

## Локальный просмотр

Установите [Quarto](https://quarto.org/docs/get-started/).
Для этого шаблона не нужны Python, R или TeX.

Из папки сайта:

```sh
quarto preview
```

Сборка без запуска сервера:

```sh
quarto render
```

Готовый сайт появится в `_site/`. Эта папка и `.quarto/` не хранятся в Git.
В GitHub Actions закреплена версия Quarto **1.11.9**.

## Персонализация

- `index.qmd` — имя, рассказ о себе, интересы и контакты.
- `_quarto.yml` — название сайта, `site-url`, ссылки GitHub и меню.
- `blog/_metadata.yml` — имя автора всех постов.
- `styles.css` — цвета, шрифты и отступы.

Логин `akhasanovv` взят из remote текущего репозитория. Если сайт будет
на другом аккаунте, замените его в `_quarto.yml` и `index.qmd`.
Удалите или замените демонстрационные пост и публикацию.

## Новый пост

Создайте отдельную папку и скопируйте заготовку:

```sh
mkdir -p blog/my-first-post
cp _templates/post.qmd blog/my-first-post/index.qmd
```

Измените заголовок, описание, дату и категории. Пишите текст в Markdown,
формулы — как `$x^2$` или в отдельном блоке `$$ ... $$`.
Уберите `draft: true`, когда пост готов: он автоматически появится в блоге,
поиске и RSS (`blog.xml`). Посты сортируются по дате, от новых к старым.
Каждому посту задавайте явную дату `YYYY-MM-DD`.

Черновики видны при `quarto preview`, но не входят в опубликованную ленту.
Их исходники остаются видимыми в публичном GitHub-репозитории.

## Новая публикация

```sh
mkdir -p publications/my-paper
cp _templates/publication.qmd publications/my-paper/index.qmd
```

Заполните метаданные `title`, `author`, `date`, `venue`, добавьте аннотацию
и ссылки на PDF, arXiv или код. Уберите `draft: true`.
Работа появится в таблице публикаций автоматически.

## Документы и приложения

Общие документы кладите в `files/`: вся папка копируется в готовый сайт.
Примеры ссылок:

```markdown
<!-- На главной странице -->
[CV](files/cv.pdf)

<!-- В blog/my-first-post/index.qmd -->
[Конспект](../../files/notes.pdf)
```

Файлы конкретного поста можно хранить рядом с `index.qmd` и ссылаться
на них как `[Скачать](notes.pdf)`: Quarto скопирует связанный файл.
PDF обычно открывается в браузере; DOCX, презентации и архивы доступны
как файлы. Они не превращаются в HTML автоматически.

## Публикация на GitHub Pages

Шаблон сейчас лежит внутри учебного репозитория. Для личного сайта создайте
отдельный **публичный** репозиторий `akhasanovv.github.io` с веткой `main`.
Содержимое этой папки должно оказаться **в корне нового репозитория**,
включая скрытые `.github/`, `.gitignore` и `.nojekyll`.

Например, склонируйте новый репозиторий рядом с учебным. Затем из корня
учебного репозитория скопируйте исходники, исключая результаты локальной сборки:

```sh
rsync -av --exclude='_site/' --exclude='.quarto/' personal-site/ ../akhasanovv.github.io/
```

В новом репозитории:

1. Откройте **Settings → Pages → Build and deployment**.
2. В **Source** выберите **GitHub Actions**.
3. Закоммитьте исходники и отправьте их в `main`.
4. Дождитесь завершения workflow **Build and publish Quarto site**
   на вкладке **Actions**.

Сайт будет доступен по адресу `https://akhasanovv.github.io/`.
Каждый push в `main` собирает и публикует сайт. Pull request запускает
проверку сборки. Workflow можно также запустить вручную через Actions.
Личный токен не нужен: workflow использует встроенный `GITHUB_TOKEN`.

Если первый push был сделан до включения Pages, после настройки повторно
запустите workflow через **Actions → Run workflow** на ветке `main`.

Документация: [Quarto и GitHub Pages](https://quarto.org/docs/publishing/github-pages.html),
[настройка собственного workflow Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages).
