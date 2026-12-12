# DiaWheelFix

Windows 版 [Dia](https://www.diabrowser.com/) ブラウザで、マウスホイールを回してもページがスクロールしない問題を解消するツールです。

v1.0.4 からは、同じようにホイールでスクロールしない Edge-Drop でも使えます。

> 非公式ツールです。The Browser Company、Edge-Drop の開発元とは関係ありません。

## 使い方

1. [Releases](../../releases) から `DiaWheelFix.exe` をダウンロードして、好きなフォルダに置きます。置いたあとは、そのフォルダから動かさないでください。
2. `DiaWheelFix.exe` をダブルクリックして「はい」を押します。すぐに動き始め、次からは Windows にサインインすると自動で起動します。

やめるときは、`DiaWheelFix.exe` をもう一度ダブルクリックして「はい」を押します。ツールが止まり、自動起動も解除されます。

署名のない exe なので、ダウンロードした直後は SmartScreen の警告が出ることがあります。そのときは「詳細情報」を押してから「実行」を押すと起動できます。

### アップデート

v1.0.1 から、起動したときと1日に1回、GitHub で新しいバージョンがあるかを確かめます。新しいバージョンがあるときだけ、ダウンロードページを開くかを聞く画面が出ます。パソコンの情報は送りません。v1.0.0 は確かめません。

アップデートは、次の手順で行ってください。

1. 今の `DiaWheelFix.exe` をダブルクリックして「はい」を押し、いったんアンインストールします（動いている間は exe を上書きできないためです）。
2. [Releases](../../releases) から新しい `DiaWheelFix.exe` をダウンロードし、同じ場所に上書きします。
3. 新しい `DiaWheelFix.exe` をダブルクリックして「はい」を押します。

### コマンドでの操作

上級者向けに、次のコマンドも使えます。

- `DiaWheelFix.exe --install`：確認の画面を出さずにインストールします
- `DiaWheelFix.exe --uninstall`：確認の画面を出さずにアンインストールします

## 自分でビルドする

Windows に標準で入っている C# コンパイラ（.NET Framework 4）だけでビルドできます。

```bat
src\build.cmd
```

## 注意

- Dia と Edge-Drop の内部構造に依存しています。それぞれのアップデートで動かなくなる可能性があります。
- 動作を確認したバージョン：Dia 1.9.0.292、Edge-Drop 0.3.1.0

## ライセンス

[MIT](LICENSE)

---

# DiaWheelFix (English)

A tool that fixes an issue in the Windows version of the [Dia](https://www.diabrowser.com/) browser where pages don't scroll when you turn the mouse wheel.

Starting with v1.0.4, it also works with Edge-Drop, which doesn't scroll with the mouse wheel either.

> This is an unofficial tool. It is not affiliated with The Browser Company or the developer of Edge-Drop.

## Usage

1. Download `DiaWheelFix.exe` from [Releases](../../releases) and put it in any folder you like. Don't move it out of that folder afterwards.
2. Double-click `DiaWheelFix.exe` and click "Yes". It starts right away, and from then on it starts automatically when you sign in to Windows.

To stop using it, double-click `DiaWheelFix.exe` again and click "Yes". The tool stops, and automatic startup is turned off.

The exe is not signed, so a SmartScreen warning may appear right after you download it. If it does, click "More info" and then "Run anyway" to start it.

### Updates

Starting with v1.0.1, the tool checks GitHub for a newer version when it starts and once a day after that. Only when one is available does it ask whether to open the download page. It sends no information about your PC. v1.0.0 doesn't check.

To update:

1. Double-click the current `DiaWheelFix.exe` and click "Yes" to uninstall it (the exe can't be overwritten while it is running).
2. Download the new `DiaWheelFix.exe` from [Releases](../../releases) and overwrite the old one in the same place.
3. Double-click the new `DiaWheelFix.exe` and click "Yes".

### Command-line use

For advanced users, the following commands are also available:

- `DiaWheelFix.exe --install`: Installs without showing a confirmation dialog
- `DiaWheelFix.exe --uninstall`: Uninstalls without showing a confirmation dialog

## Building it yourself

You can build it with only the C# compiler that comes with Windows (.NET Framework 4).

```bat
src\build.cmd
```

## Notes

- It depends on the internal structure of Dia and Edge-Drop. An update to either app may stop it from working.
- Tested with: Dia 1.9.0.292, Edge-Drop 0.3.1.0
- The confirmation dialogs are in Japanese.

## License

[MIT](LICENSE)
