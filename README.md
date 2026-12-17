# Legacy iOS Apps — Cydia repo (iOS 6)

Cydia-репозиторий: **https://konsglus-lab.github.io/legacyIOSBYapps/**

Добавить в Cydia: `cydia://url/https://cydia.saurik.com/api/share#?source=https://konsglus-lab.github.io/legacyIOSBYapps/`
(или Sources → Edit → Add → ввести URL репозитория).

## Структура

- `Release` — описание репозитория (Origin, Label, Description)
- `Packages` — индекс пакетов (генерируется из `.deb` в `debs/`)
- `debs/` — файлы `.deb`
- `depictions/` — страницы описания пакетов (`depictions/<id>/info.xml` и `changelog.xml`)
- `CydiaIcon.png` — иконка репозитория
- `index.html` — веб-страница репозитория
- `repo.xml` — ссылки в подвале страниц описания
- `.nojekyll` — отключает Jekyll на GitHub Pages

## Как добавить новый пакет

1. Положить `.deb` в папку `debs/`.
2. Обновить `Packages`: для каждого `.deb` нужен блок с полями из его `control`
   (`Package`, `Name`, `Version`, `Section`, `Maintainer`, `Author`, `Depends`,
   `Architecture`, `Description`) плюс:
   - `Filename: ./debs/<имя файла>.deb`
   - `Size: <размер в байтах>`
   - `Installed-Size: <из control>`
   - `MD5sum`, `SHA1`, `SHA256` файла
   - `Depiction: https://konsglus-lab.github.io/legacyIOSBYapps/depictions/?p=<Package>`
3. При желании создать `depictions/<Package>/info.xml` и `changelog.xml` (по образцу `com.example.kufar6`).
4. Удалить старый `Packages.gz` / `Packages.bz2` и при необходимости пересоздать `Packages.gz`:
   `gzip -c Packages > Packages.gz` (Cydia читает и несжатый `Packages`).
5. Закоммитить и запушить в `main`. В настройках GitHub: Settings → Pages → Source: `main` / `/ (root)`.

## Публикация

```sh
git init
git add .
git commit -m "Cydia repo for iOS 6"
git branch -M main
git remote add origin https://github.com/konsglus-lab/legacyIOSBYapps.git
git push -u origin main
```

Затем включить GitHub Pages (Settings → Pages → Deploy from a branch → `main` → `/ (root)`).

## Пакеты

| Пакет | Версия | Описание |
|---|---|---|
| `com.example.kufar6` (Kufar) | 1.0-preRelese-1+debug | Неофициальный клиент Kufar для iOS 6.1.2 |
