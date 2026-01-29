Команда

git config --get-all <key>


використовується для отримання всіх значень певного Git-параметра, якщо він може бути заданий декілька разів.

Базовий синтаксис
git config --get-all <section.key>


Наприклад:

git config --get-all user.name


Виведе усі значення user.name, якщо вони визначені в різних рівнях конфігурації.

Навіщо потрібен --get-all

Звичайна команда:

git config --get user.name


повертає тільки одне (перше знайдене) значення.

Але деякі параметри можуть:

бути задані кілька разів;

або існувати одночасно в різних конфігах:

system

global

local (repo)

--get-all покаже всі.

Типові приклади
🔹 Подивитися всі remotes
git config --get-all remote.origin.url


Корисно, якщо репозиторій має кілька URL (fetch/push).

🔹 Подивитися всі email
git config --get-all user.email


Може бути корисно, якщо:

глобально один email

локально в репозиторії інший

🔹 Подивитися всі alias-и
git config --get-all alias.co

Разом із рівнями конфігурації

Щоб явно подивитися, звідки беруться значення:

git config --system --get-all <key>
git config --global --get-all <key>
git config --local  --get-all <key>


Наприклад:

git config --global --get-all user.email

Корисні суміжні команди
Команда	Що робить
git config --list	Показує весь конфіг
git config --show-origin --get-all user.email	Показує файл-джерело
git config --unset-all <key>	Видаляє всі значення
git config --add <key> <value>	Додає ще одне значення
Коротко

--get → одне значення

--get-all → усі значення параметра

Корисно для user.*, remote.*, alias.*, url.*