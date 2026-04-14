# python-Web-scrapping

```
import requests
from bs4 import BeautifulSoup
from urllib.parse import urljoin

# Определяем список ключевых слов
KEYWORDS = ['дизайн', 'фото', 'web', 'python']

URL = 'https://habr.com/ru/articles/'
HEADERS = {
    'User-Agent': 'Mozilla/5.0'
}

response = requests.get(URL, headers=HEADERS)
response.raise_for_status()

soup = BeautifulSoup(response.text, 'html.parser')
articles = soup.find_all('article')

for article in articles:
    preview_text = article.get_text(separator=' ', strip=True).lower()

    if any(keyword.lower() in preview_text for keyword in KEYWORDS):
        time_tag = article.find('time')
        date = time_tag.text.strip() if time_tag else 'Нет даты'

        title_tag = article.find('h2')
        link_tag = title_tag.find('a') if title_tag else None

        title = link_tag.text.strip() if link_tag else 'Нет заголовка'
        link = urljoin(URL, link_tag.get('href')) if link_tag else 'Нет ссылки'

        print(f'{date} – {title} – {link}')
```


Как это работает:

 - забирает страницу со свежими статьями;

 - ищет все карточки статей;

 - берет весь текст превью карточки;

 - проверяет, встречается ли хотя бы одно ключевое слово;

 - выводит дату, заголовок и ссылку.
