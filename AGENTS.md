# Правила выпуска

- Публикуй подписанные APK и AAB из одного выпуска веб-клиента и MCP. Версия задаётся в `artifact-release.json` серверного репозитория и используется в теге `v<версия>`, именах файлов и README. Каждый выпуск Android получает новый возрастающий `versionCode`. [Общие правила](https://github.com/degtech-official/w22ndc/blob/main/docs/artifact-versioning.md)
- Сверяй SHA-256 опубликованных файлов и копий в `shared_dir/w22ndc`.
