# Работа с Git

## Если проект уже опубликован

```bash
git clone https://github.com/denisdeli293-code/Digital-Library.git
cd Digital-Library
git remote -v
```

## Команды для первоначального создания локального репозитория

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/denisdeli293-code/Digital-Library.git
git push -u origin main
```

Эта последовательность предназначена для нового пустого удаленного репозитория. Для уже созданного репозитория следует использовать clone.

## Сохранение новых изменений

```bash
git status
git add .
git commit -m "Update project"
git push origin main
```

Файлы документации опубликованы через интерфейс GitHub API; команды приведены для выполнения в локальном Git Bash.
