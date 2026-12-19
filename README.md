# terraform-github

Управление учебным репозиторием GitHub через Terraform: репозиторий, защита ветки main, коллаборатор и webhook.

## Запуск

1. Скопируйте пример переменных и замените заглушки своими значениями:

       cp terraform.tfvars.example terraform.tfvars

2. Задайте токен GitHub (classic, public_repo, read:org) в текущем терминале, ввод скрыт:

       read -r -s -p 'GitHub token: ' GITHUB_TOKEN
       printf '\n'
       export GITHUB_TOKEN

3. Инициализируйте проект и примените проверенный план:

       terraform init
       terraform plan -out=lab.tfplan
       terraform show lab.tfplan
       terraform apply lab.tfplan

Для новой инфраструктуры имя репозитория должно быть свободно. Для существующей нужен исходный state или импорт объектов: клонирование Git-репозитория не восстанавливает состояние Terraform.
