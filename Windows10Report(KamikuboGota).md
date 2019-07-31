# Windows10レポート
## アップデート履歴
|配布日|   ver   |    build   |   コード名   |   アップデート名称   |   概要   |
|:----:|:--------------:|:----------:|:------------:|:--------------------:|:--------:|
|2015/07/29| 1507 | 10240 |Threshold(TH1)|RTM|最初のWindows10|
|2015/11/12| 1511 | 10586 |Threshold2(TH2)|November Update|最初のアップデート|
|2016/08/02| 1607 | 14393 |Redstone1(RS1)|Anniversary Update|新シリーズ。Pen、コルタナ強化。WindowsHello|
|2017/04/11| 1703 | 15063 |Redstone2(RS2)|Creators Update|3D、MR対応。 ここから年2回のアップデート|
|2017/10/17| 1709 | 16299 |Redstone3(RS3)|Fall Creators Update|Fluent Design。OneDrive OnDemand。マイ連絡先|
|2018/04/30| 1803 | 17134 |Redstone4(RS4)|April 2018 Update|Windows Timeline、近距離共有、診断データ|
|2018/10/02| 1809 | 17763 |Redstone5(RS5)|October 2018 Update|Sets。Redstoneシリーズの最後|
|2019/05/21| 1903 | 18362 |19H1|May 2019 Update|今回のアップデート|
*****

## 今回のアップデートの大まかな内容

* セキュリティ機能の追加
* 展開と更新の管理を効率化
* デバイスの継続的な管理を簡素化するための機能強化
* 生産性向上を目的としての機能強化

 詳しくは[こちら](https://blogs.windows.com/japan/2019/05/30/what-s-new-for-it-pros-in-windows-10-version-1903/#4vzLwuk47m1aF8Ku.97
)

## バージョン番号、ビルド番号

 
 >* バージョン番号はプログラムの機能や開発時期、<br>リンクするライブラリ・モジュールのバージョンの違いなどに応じて与えられる番号
  <br><br>
 > * ビルド番号はビルドした回数を反映した、最終生成物の識別用の番号

## エディション

|エディション|  概要  |
|:----------:|:------:|
|Windows 10 HOME|個人ユーザー向けのPCやタブレットを対象としています。<br>Windows 8.1 の後継です。|
|Windows 10 Mobile|個人ユーザー向けのスマートフォンや小型のタブレットを対象としています。 Windows Mobile 8.1 の後継です。|
|Windows 10 Pro|小規模企業向けのPCやタブレットを対象としています。<br>Windows 8.1 Pro の後継です。|
|Windows 10 Enterprise|企業向けの PC やタブレットを対象としています。<br>Windows 8.1 Enterprise の後継です。|
|Windows 10 Mobile Enterprise|企業向けのスマートフォンや小型のタブレットを対象としています。|
|Windows 10 Education|教育機関向けの PC やタブレットを対象としています。<br>Windows 8.1 Enterprise の後継です。|
|Windows 10 IoT Core|IoT（Internet Of Things、モノのインターネット）向けで、<br>小さいデバイスを対象としています。|
 
## バージョン、ビルド番号、エディション確認方法

* [スタートボタン]→[設定]→[システム]→[バージョン情報]
* デスクトップ左下の検索フォームに「winver」と入力し表示される「winver」をクリック
* 「Windows」キーを押しながら「R」キーを押すと<br>
「ファイル名を指定して実行」ウィンドウが表示されるので名前欄に「winver」と入力し、「OK」をクリック
* コマンドプロンプトを起動し「winver」と入力し、「Enter」キーを押す 

![無題](https://user-images.githubusercontent.com/51141271/62228399-8bc95680-b3f8-11e9-9c61-34ce1cbcbad0.png)

#### 自分が使っているPCのバージョン、ビルド番号、エディション

     Windows10 Home(ver.1903 build.18362.145)

## Insider Preview

開発中のバージョンをインストールできる機能。
Windows 10がリリースされる前から提供されているプログラムで、次期バージョンの機能をいち早く利用できる。
ユーザーからのフィードバッグは早いタイミングで反映されることがあり、便利なこともあるが製品としてリリースされる前のバージョンなのでバグは残っており注意は必要。
<br>そのため、Insider Previewのインストールページには、PCがクラッシュしてファイルが破損する可能性があるので、
すべてのデータをバックアップするように注意書きがある。<br>Insider Previewは導入するビルドのタイミングによって、「Slow Ring」と「Fast Ring」の2種類が用意されている。<br>まずマイクロソフト社内で検証されるOSG Ringを経たバージョンが、「Fast Ring」として公開される。ここである程度情報を集めたあと、「Slow Ring」として公開される。つまり、「Fast Ring」はリスクが高く、「Slow Ring」は製品版に近いということだ

## Sand Box

信頼できないソフトを一時的に実行するための独立したデスクトップ環境。インストールされたアプリや、そのアプリが行った改変は仮想環境の外に一切影響を及ぼさない。また「Windows Sandbox」を終了すると、仮想環境内で行われたすべての変更は失われる。使い捨てできる安全な実験環境。<br>
「Windows Sandbox」を利用するには、「Windows 10 Pro」、「Windows 10 Enterprise」環境が必要。
 
## WSL

「Windows Subsystem for Linux」の略。<br>
Windows 10からLinuxを利用するための仕組み。<br>
Linuxは、ほぼ通常のディストリビューションが利用でき、各ディストリビューション用のパッケージシステムがそのまま利用できる。このWSLを使うことで、Windows 10のコマンドライン環境が「劇的」に強化される。

## 感想

自分はPCについてよく知らなかったのですが(アップデートの名称等など知りもしなかった)、<br>今回レポートを作成する上で様々なことを
調べて今までの自分ならば知るよしのない便利な機能、Sand Box（後で知ったが自分のPCでは使用できない）やInsider Previewなどを知れたりして、<br>Windows10のアップデートの内容などのPCに関する興味が増したように感じます。


## 参考Webページ

[https://blogs.windows.com/japan/2019/05/30/what-s-new-for-it-pros-in-windows-10-version-1903/#4vzLwuk47m1aF8Ku.97
](https://blogs.windows.com/japan/2019/05/30/what-s-new-for-it-pros-in-windows-10-version-1903/#4vzLwuk47m1aF8Ku.97
)

[https://www.atmarkit.co.jp/icd/root/69/65528369.html](https://www.atmarkit.co.jp/icd/root/69/65528369.html
)

[https://www.atmarkit.co.jp/ait/articles/1804/13/news024.html](https://www.atmarkit.co.jp/ait/articles/1804/13/news024.html)

[https://ascii.jp/elem/000/001/099/1099995/](https://ascii.jp/elem/000/001/099/1099995/)

[https://forest.watch.impress.co.jp/docs/news/1159349.html](https://forest.watch.impress.co.jp/docs/news/1159349.html)

[https://www.atmarkit.co.jp/ait/articles/1903/18/news031.html](https://www.atmarkit.co.jp/ait/articles/1903/18/news031.html)

[https://pc-karuma.net/windows-10-edition/](https://pc-karuma.net/windows-10-edition/)

[https://pc-karuma.net/windows-10-winver/](https://pc-karuma.net/windows-10-winver/)