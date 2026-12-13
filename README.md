# mGBA Save Editor Plugins

This repository collects save-editor plugins for the mGBA Android app (unofficial fork).

A plugin is a single JSON file that tells the app's save editor which values in a game's save data can be viewed and changed.

The app downloads plugins from here, per game, from the game's save editor screen.

## Folder layout

Plugins live in folders by platform first, then by language: `<platform>/<language>/<plugin>.json`.

The platform is one of `gb` (Game Boy), `gbc` (Game Boy Color), or `gba` (Game Boy Advance).

The language is the language the plugin's labels are written in, written as a language tag such as `ja`, `en`, `zh-CN`, `zh-TW`, `ko`, `es`, `pt-BR`, `fr`, `de`, `it`, `ru`, `uk`, `pl`, `tr`, `ar`, `id`, `vi`, `th`, or `hi`.

For example, a Japanese plugin for a Game Boy game goes in `gb/ja/`.

## File names

Use lowercase, descriptive file names that say which game the plugin is for, ending in `.json`.

For example: `gb/ja/dqm1.json`.

## How to contribute

Fork this repository, add your plugin's `.json` file in the right platform and language folder, and open a pull request.

You can also write and check a plugin file with the SaveEditPluginMaker tool (a Windows program) and upload the finished file the same way.

A plugin must contain at least one editable entry.

Checksums are an optional part of a plugin that has entries, for games whose save data has one.

## Safety

Every plugin is validated by the app when it is downloaded.

A plugin that does not pass validation, or that does not match the game's save data, is not imported.

Plugins contain data only: no code, no expressions.

---

# mGBA セーブエディタ用プラグイン

このリポジトリは、mGBA Android アプリ（非公式フォーク）のセーブエディタ用プラグインを集めた場所です。

プラグインは JSON ファイル1つで、そのゲームのセーブデータのどこをどう見たり変えたりできるかをアプリに伝えます。

アプリは、ゲームごとのセーブエディタの画面から、ここにあるプラグインをダウンロードできます。

## フォルダの分け方

プラグインは、機種 → 言語の順のフォルダに入れます: `<機種>/<言語>/<プラグイン>.json`。

機種は `gb`（ゲームボーイ）、`gbc`（ゲームボーイカラー）、`gba`（ゲームボーイアドバンス）のどれかです。

言語は、プラグインの項目名が書かれている言語で、`ja`、`en`、`zh-CN`、`zh-TW`、`ko`、`es`、`pt-BR`、`fr`、`de`、`it`、`ru`、`uk`、`pl`、`tr`、`ar`、`id`、`vi`、`th`、`hi` のような言語タグで書きます。

たとえば、ゲームボーイ用ゲームの日本語プラグインは `gb/ja/` に入ります。

## ファイル名

どのゲーム用か分かる、小文字のファイル名にし、末尾は `.json` にしてください。

例: `gb/ja/dqm1.json`。

## 追加のしかた

このリポジトリをフォークし、プラグインの `.json` ファイルを正しい機種と言語のフォルダに入れて、プルリクエストを送ってください。

作成ツールの SaveEditPluginMaker（Windows 用ソフト）でプラグインを作って確かめ、できたファイルを同じように上げることもできます。

プラグインには、編集できる項目が1つ以上必要です。

チェックサムは、セーブデータにチェックサムがあるゲームのために、項目のあるプラグインへ付け足せる任意の部分です。

## 安全について

プラグインは、アプリがダウンロードするときに全て検証します。

検証に通らないもの、そのゲームのセーブデータに合わないものは、取り込まれません。

プラグインの中身はデータだけです。コードや式は入りません。
