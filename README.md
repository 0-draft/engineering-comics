<img src="./docs/banner.png" alt="wtfe² — WTF, Engineer? An xkcd strip shown in the original and with Japanese lettering side by side" width="100%" />

# Engineering Comics (wtfe²)

A site of comics about building software, in English and Japanese. On the site it is called wtfe², short for "WTF, Engineer?": <https://0-draft.github.io/engineering-comics/>

**English** | [日本語](./README.ja.md)

Where the license or the creator allows it, the strip gets Japanese lettering in place of the English. The other strips are retold in our own words and linked. Every page has a short note, a takeaway, and the credit the license asks for; lettered strips also have a transcript in both languages.

<img src="./docs/compare-turnoff-git-submodules.png" alt="TurnOff.us 'git submodules adoption flow': the original on the left, the Japanese edition on the right" width="100%" />

*“git submodules adoption flow” by Daniel Stori, [turnoff.us](https://turnoff.us/geek/git-submodules/), CC BY-NC-SA 4.0. Right: Japanese adaptation by wtfe2, same license.*

## Comics on the site

| Site | Creator | License | Here |
| --- | --- | --- | --- |
| [xkcd](https://xkcd.com/) | Randall Munroe | CC BY-NC 2.5 | Lettered in Japanese |
| [TurnOff.us](https://turnoff.us/) | Daniel Stori | CC BY-NC-SA 4.0 | Lettered in Japanese |
| [Browserling Comics](https://comic.browserling.com/) | Browserling | CC BY-NC 4.0 | Lettered in Japanese |
| [Bonkers World](https://bonkersworld.net/) | Manu Cornet | CC BY-NC-ND 3.0, translations allowed by the author | Lettered in Japanese |
| [Abstruse Goose](https://github.com/s-macke/Abstruse-Goose-Archive) | anonymous | CC BY-NC 3.0 US | Lettered in Japanese |
| [SMBC](https://www.smbc-comics.com/) | Zach Weinersmith | © Zach Weinersmith | Lettered in Japanese |
| [Existential Comics](https://existentialcomics.com/) | Corey Mohler | none published | Explained |
| [MonkeyUser](https://www.monkeyuser.com/) | uncredited | all rights reserved | Explained |
| [The Daily WTF](https://thedailywtf.com/) | Alex Papadimoulis, Remy Porter | copyright Inedo | Explained |
| [CommitStrip](https://www.commitstrip.com/en/) | Etienne Issartial, Thomas Gx | non-commercial use with credit | Explained |
| [The Oatmeal](https://theoatmeal.com/) | Matthew Inman | copyright | Explained |
| [PHD Comics](https://phdcomics.com/) | Jorge Cham | © Jorge Cham | Lettered in Japanese |

The site carries no ads, sponsorships or affiliate links, because the comics it adapts are licensed for non-commercial use only.

If you made one of these comics and want something changed or removed, [open an issue](https://github.com/0-draft/engineering-comics/issues). Requests from creators come first.

## Development

Requires Node 24+ and pnpm.

```sh
pnpm install
pnpm dev            # http://localhost:4321/engineering-comics/
```

[docs/development.md](docs/development.md) covers how the lettering works, how to add a strip, and the checks to run.

## License

- Code: [MIT](LICENSE).
- Text written for this site (notes, descriptions, interface): [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Translations of a comic follow that comic's license.
- Comics belong to their creators. Each page names the original, its author and its license, and adapted images are shared under the original's license.
