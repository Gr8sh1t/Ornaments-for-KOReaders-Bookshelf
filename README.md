# Bookshelf ornament packs

Ornament packs for [Bookshelf](https://github.com/AndyHazz/bookshelf.koplugin), a bookshelf plugin for KOReader. This repository hosts the packs for download, offers a pack builder for custom selections, and contains the automatic build that you can reuse for your own packs. Bookshelf 5.3 or newer is required.

## Available packs

### Hatsune Miku: Project Mirai 2

Figures and objects from the game. [Release page](../../releases/tag/miku-pm2) · [Preview]([https://OWNER.github.io/REPO/miku-pm2/](https://zappic3.github.io/Ornaments-for-KOReaders-Bookshelf/miku-pm2/))

| Pack | Contents |
|---|---|
| [miku-pm2-figures](../../releases/download/miku-pm2/miku-pm2-figures.zip) | Figures in frontal and rotated view, with outline |
| [miku-pm2-figures-front](../../releases/download/miku-pm2/miku-pm2-figures-front.zip) | Figures in frontal view, with outline |
| [miku-pm2-figures-rotated](../../releases/download/miku-pm2/miku-pm2-figures-rotated.zip) | Figures in 45° rotated view, with outline |
| [miku-pm2-figures-no-outline](../../releases/download/miku-pm2/miku-pm2-figures-no-outline.zip) | Figures in frontal and rotated view, without outline |
| [miku-pm2-posters](../../releases/download/miku-pm2/miku-pm2-posters.zip) | Posters and paintings |
| [miku-pm2-all-no-outline](../../releases/download/miku-pm2/miku-pm2-all-no-outline.zip) | Everything, without outline |

## Download and install

Download a pack from the list above or from the [Releases](../../releases) page. Each pack is a separate zip file, so you only download what you want.

The [preview site](https://zappic3.github.io/Ornaments-for-KOReaders-Bookshelf/) shows the contents of every pack. Its [pack builder]([https://OWNER.github.io/REPO](https://zappic3.github.io/Ornaments-for-KOReaders-Bookshelf/builder/) lets you put together your own selection: choose which parts to include, remove single images, and switch the outline on or off. The outline can also be given a different width and colour. The builder creates the zip in your browser and includes a matching `ornaments.json` with the descriptions.

To install a pack, extract the zip into Bookshelf's ornaments folder on your reader:

- `koreader/settings/bookshelf/ornaments/`
- on Kobo: `.adds/koreader/settings/bookshelf/ornaments/`

Each zip contains one folder, which Bookshelf shows as its own pack. Open the Bookshelf theme library again if the pack doesn't appear right away.

## Make your own packs

You can use this repository to build packs from your own images. Fork it, add your images in folders, and describe the packs in `packs.yml`. A GitHub Actions workflow then resizes the images, adds the outline, writes the `ornaments.json` files, publishes the zips as releases and updates the preview site and the builder. Nothing has to be installed on your computer.

The step-by-step setup is in the [getting started guide](docs/getting-started.md). Every option of `packs.yml` is listed in the [reference](docs/packs.md).

## Credits

The artwork in the packs is taken from the games and other works named in the pack lists and belongs to their rights holders. This repository is not affiliated with them.
