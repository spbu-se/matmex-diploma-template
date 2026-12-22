# PySATL-expert: Рекомендательная система распознавания распределений

Материалы, исходники отчётов и презентации бакалаврской ВКР. СПбГУ, кафедра системного программирования, образовательная программа «Технологии программирования», 2026–2027 гг.

- **Автор:** Крымцев Евгений Сергеевич, группа `23.Б09-мм`
- **Научный руководитель:** к. ф.-м. н., доцент Гориховский В. И.
- **Консультант:** старший разработчик ООО «Юниверс Дата» Миронов А. В.
- **Репозиторий кода:** [PySATL/pysatl-expert](https://github.com/PySATL/pysatl-expert) (ветка `refactor/architecture`, [PR #7](https://github.com/PySATL/pysatl-expert/pull/7); ветка `feat/tabular-models-and-dataset` готовится к публикации)

## Материалы по этапам HWProj

### Финальная фаза (осень 2026)
- **Подробный отчёт (LaTeX):** [vkr.tex](vkr.tex) (`000_intro.tex` – `050_conclusion.tex`, [vkr.bib](vkr.bib))
- **Слайды презентации (Beamer):** [talk.tex](talk.tex)
- **Краткая аннотация на 1 страницу:** [abstract.tex](abstract.tex)
- **Одностраничный отчёт по практике (7-й семестр):** [one_page_report.tex](one_page_report.tex)
- **Планы на следующий семестр:** [docs/NEXT_SEMESTER.md](docs/NEXT_SEMESTER.md)

### Первая фаза (октябрь 2026) и обзор литературы
- [Аннотация (фаза 1)](docs/ANNOTATION.md)
- [Цель и задачи (фаза 1)](docs/OBJECTIVE.md)
- [Основные источники и комментарии](docs/MATERIALS.md)
- [Требования к системе](docs/REQUIREMENTS.md)
- [Каталог 123 источников](research-library/catalog.md) ([интерактивная версия](research-library/index.html))

## Сборка PDF

Требуются XeLaTeX, BibTeX, `latexmk`, шрифты CMU, `FreeSerif` и `DejaVuSansMono`. Из корня репозитория:

```sh
make vkr.pdf
make talk.pdf
latexmk -xelatex abstract.tex
latexmk -xelatex one_page_report.tex
```

Скомпилированные PDF-файлы не хранятся в Git (загружаются в HWProj и собираются в GitHub Actions для `vkr.pdf` и `talk.pdf`).
