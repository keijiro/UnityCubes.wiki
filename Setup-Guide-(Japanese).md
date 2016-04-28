## MadMapper のインストール

まずは MadMapper の Your Space ページを開きます。

http://www.madmapper.com/yourspace/

![screenshot](Images/mm-yourspace1.png)

上のボックスにシリアルナンバーを入力して Submit します。するとダウンロードページが開きます。

![screenshot](Images/mm-yourspace2.png)

UTJ で所有している MadMapper のライセンスは 1.x 時代のものであるため、少し古めのバージョンを使う必要があります。”Older Versions” の中から ”Download MadMapper 1.7.3” のリンクをクリックしてダウンロードします。

ダウンロードした dmg ファイルをダブルクリックすると、こいつをアプリケーションフォルダへ放り込め、みたいな意図のウインドウが開くので、指示通りに放り込みます。

![screenshot](Images/mm-install1.png)

インストールは完了です。アプリケーションフォルダから MadMapper を実行します。

![screenshot](Images/mm-install2.png)

するとアクティベーションのためのオーソライズダイアログが開きます。

![screenshot](Images/mm-launch1.png)

シリアルナンバーを入力するとアクティベーション完了です。MadMapper が起動するはずです。

![screenshot](Images/mm-launch2.png)

## UnityCubes のインストール

下記の releases ページから UnityCubes.dmg をダウンロードします。

https://github.com/keijiro/UnityCubes/releases

![screenshot](Images/uc-download.png)

dmg ファイルをダブルクリックして開くと、中に３つのファイルがあります。これをどこか適当なところ（デスクトップなど）へコピーします。

![screenshot](Images/uc-install.png)

ためしに UnityCubes をダブルクリックして起動してみてください。もしかすると、開発元が不明なので開きたくないです、みたいな意図のダイアログが表示されて阻止されるかもしれません。

![screenshot](Images/uc-open1.png)

これが表示された場合は、UnityCubes を右クリックして、その中から「開く」(Open) を実行します。

![screenshot](Images/uc-open2.png)

すると、開発元が不明だけど開いていいか？みたいな意図のダイアログが表示されるので、「開く」を選択します。

![screenshot](Images/uc-open3.png)

この作業は最初の１回だけ行っておけば、次からはダブルクリックだけで起動できるようになります。

## 起動

- Mac を起動する。
- プロジェクターを接続する。
- ディスプレイのミラーモードをオフにする。ミラーモードは ⌘+F1 でトグルします。
- UnityCubes.mad をダブルクリックで開く。MadMapper が自動的に起動します。
- MadMapper をフルスクリーンモードにする（メニューの “Output” から “Full Screen Mode” を選択）。
- UnityCubes （Unity ロゴがアイコンのアプリ）を起動する。

この時点ではまだ何も画面に表示されないかもしれません。とりあえず放置して、次の調整の手順を行ってください。

## 調整

MadMapper からプロジェクションされる Unity ロゴの位置と、実際の看板に描かれている Unity ロゴの位置を、ぴったりと一致させる必要があります。この操作は MadMapper 上で行います。

まず、Media Input タブ（左端のタブ）で “Images” の “Logo” を選択します。

![Change Input](http://keijiro.github.io/EdixDemo/input.png)

これでプリセットの Unity ロゴがプロジェクションされるようになります。

次に、Output プレビュー（右側の画面）内のサーフェスを動かして、プロジェクションされるロゴと実物のロゴを一致させます。

![Adjusting](http://keijiro.github.io/EdixDemo/adjusting1.png)

どれだけ頑張ってもピッタリ一致することはないので、ほどほどのラインで妥協しましょう。下の写真ぐらいフィットすれば十分だと思います。

![Adjusting](http://keijiro.github.io/EdixDemo/adjusting2.jpg)

最後に、Media Input タブで “Syphon” の “UnityCubes - Main Camera” を選択します。これで Unity の画面のプロジェクションが始まるはずです。

![Change Input](http://keijiro.github.io/EdixDemo/camera.png)

## 終了・中断

Mac をスリープさせると、マルチモニター出力の設定がおかしな状態になりやすいです。終了・中断する際には、Unity および MadMapper を終了させて、プロジェクターの HDMI ケーブルを抜いてから落とすようにしてください。

## 撤収時に気をつけること

レンタルした Mac を使用した場合、返却前に MadMapper の認証解除を行うようにしてください。メニュー “MadMapper” の “De-authorize MadMapper…” より解除できます。

![Deauthorize](http://keijiro.github.io/EdixDemo/deauthorize.png)

この手続きはネットワークに接続した状態でないと実行できません。ネットワーク接続が確保できる場所まで持ち帰ってから実施するようにしてください。

## トラブルシューティング

**MadMapper で “Full Screen Mode” を選択すると、プロジェクター側の画面ではなく、MacBook 側でフルスクリーンになる。**

出力先として正しいプロジェクターが選択されていない可能性があります。”Outputs” タブで “Main Projector” を選択したあと、“Output Destination” で正しい出力先がアサインされているかどうか確かめてください。

![Projector](http://keijiro.github.io/EdixDemo/projector.png)
