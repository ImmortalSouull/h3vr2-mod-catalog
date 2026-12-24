# H3VR2 Mod Catalog

The open list of mods that **H3VR2 Mod Manager** shows on its *Catalog* page.

* Every entry points at one exact `.qmod` file and its SHA-256. The manager downloads the file, checks the
  checksum and refuses a file that changed after it was listed.
* Mods by other authors are marked *third-party* in the manager.
* The catalog only links to files: each mod stays its author's, under its author's terms.

## Add your mod
* Open an issue with the **Add a mod** form (or press *Suggest a mod* in the manager: it fills the form in).
* No GitHub account: send the link on Discord to `immortal_souul`.

## Report a mod
Use the **Report a mod** form (or *Report* on the mod's card in the manager). Harmful mods are removed.

## Format (`catalog.json`)
```json
{ "version": 1, "mods": [ {
  "id": "mymod", "name": "My Mod", "author": "me", "version": "1.0.0",
  "url": "https://github.com/me/mymod/releases/download/v1.0.0/mymod.qmod",
  "sha256": "<64 hex>", "game": "20261215C",
  "description": { "en": "What it does", "ru": "Что делает" },
  "tags": ["weapons"], "changes": "1.0.0: first release",
  "page": "https://github.com/me/mymod", "discord": "", "nexus": "", "image": "", "official": false } ] }
```

A build for **RETUBED** stands in the same entry (Mod Manager 1.3.0 and newer install it):
`"retubed": { "version": "1.0.0", "url": "https://github.com/me/mymod/releases/download/v1.0.0/me-MyMod-1.0.0.zip", "sha256": "<64 hex>" }`

---
# Каталог модов H3VR2
Открытый список модов для страницы «Каталог» в H3VR2 Mod Manager. Каждая запись — один `.qmod` и его SHA-256:
менеджер не поставит файл, изменённый после проверки. Чужие моды помечены как сторонние.
Сборка для RETUBED указывается в той же записи полем `retubed` (её ставит Mod Manager 1.3.0 и новее).
Добавить мод — форма **Add a mod** (или кнопка «Предложить мод» в менеджере), без GitHub — Discord `immortal_souul`.

## License
The list itself is kept by ImmortalSouull. Every mod listed here belongs to its author and stays under its author's terms; the catalog only links to the files. H3VR2 Mod Manager's terms: [LICENSE](https://github.com/ImmortalSouull/h3vr2-mod-manager/blob/main/LICENSE).

## Лицензия
Список ведёт ImmortalSouull. Каждый мод принадлежит своему автору и распространяется на его условиях; каталог только даёт ссылки на файлы. Условия H3VR2 Mod Manager: [LICENSE](https://github.com/ImmortalSouull/h3vr2-mod-manager/blob/main/LICENSE).
