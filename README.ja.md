<img src="./docs/banner.png" alt="wtfe² — WTF, Engineer? xkcd の作品を原文と日本語版で並べたもの" width="100%" />

# Engineering Comics (wtfe²)

ソフトウェア開発を描いた漫画を英語と日本語で読むサイト。サイト上の名前は wtfe² (「WTF, Engineer?」の略): <https://0-draft.github.io/engineering-comics/ja/>

[English](./README.md) | **日本語**

ライセンスか作者が認めている作品は、絵の中の英語の描き文字を日本語に差し替える。それ以外の作品は、自分たちの言葉で内容を説明してリンクする。どのページにも短い解説、「ここから学べること」、ライセンスが求めるクレジットがある。日本語にした作品には英日両方の書き起こしもある。

<img src="./docs/compare-turnoff-git-submodules.png" alt="TurnOff.us「git submodules adoption flow」。左が原画、右が日本語版" width="100%" />

*「git submodules adoption flow」Daniel Stori 作、[turnoff.us](https://turnoff.us/geek/git-submodules/)、CC BY-NC-SA 4.0。右は wtfe2 による日本語の翻案で、ライセンスは原作と同じ。*

## 載せている漫画

| サイト | 作者 | ライセンス | このサイトでの扱い |
| --- | --- | --- | --- |
| [xkcd](https://xkcd.com/) | Randall Munroe | CC BY-NC 2.5 | 日本語版あり |
| [TurnOff.us](https://turnoff.us/) | Daniel Stori | CC BY-NC-SA 4.0 | 日本語版あり |
| [Browserling Comics](https://comic.browserling.com/) | Browserling | CC BY-NC 4.0 | 日本語版あり |
| [Bonkers World](https://bonkersworld.net/) | Manu Cornet | CC BY-NC-ND 3.0 (作者が翻訳を許可) | 日本語版あり |
| [Abstruse Goose](https://github.com/s-macke/Abstruse-Goose-Archive) | 匿名 | CC BY-NC 3.0 US | 日本語版あり |
| [SMBC](https://www.smbc-comics.com/) | Zach Weinersmith | © Zach Weinersmith | 日本語版あり |
| [Existential Comics](https://existentialcomics.com/) | Corey Mohler | 記載なし | 解説あり |
| [MonkeyUser](https://www.monkeyuser.com/) | 記載なし | 全権利留保 | 解説あり |
| [The Daily WTF](https://thedailywtf.com/) | Alex Papadimoulis、Remy Porter | 著作権は Inedo | 解説あり |
| [CommitStrip](https://www.commitstrip.com/en/) | Etienne Issartial、Thomas Gx | 非商用ならクレジット付きで利用可 | 解説あり |
| [The Oatmeal](https://theoatmeal.com/) | Matthew Inman | 著作権あり | 解説あり |
| [PHD Comics](https://phdcomics.com/) | Jorge Cham | © Jorge Cham | 日本語版あり |

翻案している作品は非商用に限って利用が許されているので、広告もスポンサーもアフィリエイトリンクも置かない。

ここに載っている漫画の作者で、変更や削除を希望する場合は [issue を立ててほしい](https://github.com/0-draft/engineering-comics/issues)。作者からの依頼を最優先で扱う。

## 開発

Node 24 以上と pnpm が必要。

```sh
pnpm install
pnpm dev            # http://localhost:4321/engineering-comics/
```

描き文字の仕組み、作品の追加手順、走らせるチェックは [docs/development.ja.md](docs/development.ja.md) にある。

## ライセンス

- コード: [MIT](LICENSE)。
- このサイトのために書いた文章 (解説、紹介文、画面の文言): [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja)。漫画の翻訳は、その作品のライセンスに従う。
- 漫画の権利は各作者にある。各ページに原作、作者、ライセンスを記載し、翻案した画像は原作と同じライセンスで公開する。
