# Paperflow | From PDF forms to Excel

[Live demo / Открыть демо](https://velar-trio-lab.vshu2025.chatgpt.site/docs/)



Repeated submissions can create duplicate orders.

**Try it**  Try the duplicate example. Change the conflicting ID to unlock the spreadsheet download.

**Scope**  Template-based text PDFs only, no scanned images. 

**Built with**  React · TypeScript · PDF.js · Excel · TypeScript

## Run locally

Node.js 24 and Python 3.11+. The demo uses Russian UI and fictional data.

```sh
npm ci
npm run build
npm test
python -m http.server 8080 --directory dist
```

Open http://localhost:8080. Publish the contents of dist on a static host. Keep private credentials outside the web build.

## Из заявок в Excel

Повторная заявка может попасть в рабочую таблицу дважды.

Выберите пример с дублем и соберите реестр. Исправьте повторный номер, затем скачайте Excel.

Текстовые PDF по образцу, без распознавания фотографий. Данные демонстрационные. Для локального запуска выполните команды выше.
