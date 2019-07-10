## Windowsとは
>Microsoft Windows（マイクロソフト ウィンドウズ）は、マイクロソフトが開発・販売する[オペレーティングシステム (OS)](https://ja.wikipedia.org/wiki/%E3%82%AA%E3%83%9A%E3%83%AC%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0) の製品群。[グラフィカルユーザインタフェース (GUI)](https://it-trend.jp/words/gui)を採用している。

### windows10アップデートの歴史

バージョン|製品名|コードネーム|[ビルド番号](https://k-tai.watch.impress.co.jp/docs/column/keyword/1117443.html)|
|---|---|---|---|
|1507|Windows 10|Threshold 1|10240|
|1511|Windows 10 November update|Threshold 2|10586|
|1607|Windows 10 Anniversary Update|Redstone 1|14393|
|1703|Windows 10 Creators Update|Redstone 2|15063|
|1709|Windows 10 Fall Creators Update|Redstone 3|16299|
|1803|Windows 10 April 2018 Update|Redstone 4|17134|
|1809|Windows 10 October 2018 Update|Redstone 5|17763|
|***1903***|***Windows 10 May 2019 Update***||

## 「Windows 10 May 2019 Update」

### 大きな機能追加や変更  

- #### Windows Sandbox  

>SandBoxとは[CPU](https://ja.wikipedia.org/wiki/CPU)の[仮想マシン支援機能（Intel VT／AMD AMD-V）](https://ja.wikipedia.org/wiki/%E3%82%A4%E3%83%B3%E3%83%86%E3%83%AB_%E3%83%90%E3%83%BC%E3%83%81%E3%83%A3%E3%83%A9%E3%82%A4%E3%82%BC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%BB%E3%83%86%E3%82%AF%E3%83%8E%E3%83%AD%E3%82%B8%E3%83%BC)を使って作ったWindows環境であり、実行しているWindows10にはSandbox内で行ったファイルやシステムの変更が一切残らないので***何の影響も及ぼさない***ようになっている。  
Sandboxの中では、**完全な初期状態のWindows OS**が動作するのでインストールされるアプリケーションからは、通常のWindows OSとは区別ができない。
ウィンドウの中で初期状態のWindows 10が動作し、システムに影響を与えることなくアプリケーションのテストなどが行える。  

- #### WSL関連の改良及び検索機能の強化  

>Windows 10側から[WSL](https://www.atmarkit.co.jp/ait/articles/1903/18/news031.html)
側の[ファイルシステム](https://ja.wikipedia.org/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0)へのアクセスが行えるようになる。[Cortana](https://support.microsoft.com/ja-jp/help/17214/cortana-what-is)と検索機能が分離することによって[ターゲットオーディエンス](https://kotobank.jp/word/%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%83%E3%83%88%E3%83%BB%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9-22515)と[ユースケース](http://e-words.jp/w/%E3%83%A6%E3%83%BC%E3%82%B9%E3%82%B1%E3%83%BC%E3%82%B9.html)に最適な独自の改善が可能になる機能が強化される。  

- #### 予約済みの記憶領域  

>利用されないストレージ領域を常に確保（予約）して、小容量のPCやローカルストレージの容量が足りないデバイスでも機能更新プログラムなどを適用するときに、予約済み記憶領域を解放して快適に***Windowsのアップデート***を可能にする。

- #### Insider Preview  
>Windows 10のInsider Previewは、***開発中のバージョンをインストールできる機能***で次期バージョンの機能をいち早く利用できる。
ただし大きなリスクがあり、完成品ではないのでバグが残っていてPCがクラッシュしてファイルが破損する可能性があるので***すべてのデータをバックアップ***するようにしなくてはならない。

- #### タスクマネージャー

>[***タスクマネージャーを起動***]→[***オプション***]→[***既定のタブを設定***]→[***パフォーマンス***]  
でタスクマネージャー起動時に開くタブが指定できるので、CPUやメモリ状態などをいつもみていたユーザーには便利な機能だ。

- #### Google Chromeの履歴がタイムラインに対応

>タイムラインで参照できるWebページは、デフォルトではMicrosoft EdgeやInternet Explorerで開いたものだけだったのでいつもGoogele Chromeを使っている人にはありがたい機能だ。  
>
>(***Web Activitiesをインストールする***)　[拡張機能「Web Activities」の配布ページ](https://chrome.google.com/webstore/detail/webactivities/eiipeonhflhoiacfbniealbdjoeoglid)  
>>[***Chromeに追加***]→[***拡張機能を追加***]  
>>でインストール完了  
>
>(***Web Activitiesのセットアップ***)  
>
>>[***灰色のWeb Activitiesのアイコン***]→[***Sign in***]→[***はい***]  
>>→[***青色のWeb Activitiesのアイコン***]→[***Default Browser***]  
>>でセットアップ完了

- #### 見やすく調整できるポインターとカーソル
>改良されたマウスポインターやテキストカーソルの設定が改
良された。
[マウスポインター](https://www.weblio.jp/content/%E3%83%9E%E3%82%A6%E3%82%B9%E3%83%9D%E3%82%A4%E3%83%B3%E3%82%BF)は***16段階***あり、色の変更もできる。
[テキストカーソル](https://kotobank.jp/word/%E3%82%AB%E3%83%BC%E3%82%BD%E3%83%AB-2168)も***20段階***で幅広くすることが可能になる。

- #### ライトテーマ
>Windows 10は白（ライト）と黒（ダーク）のカラーモードをがある。
>
>(***バージョンの確認の方法***)  
>
>>[***設定***]→[***システム***]→[***Windowsの仕様***]→[***バージョン情報***]  
>>でバージョンを確認できる。    
>
>(***ライトテーマの設定の方法***)  
>
>>[***設定***]→[***個人用設定***]→[***テーマ***]→[***ライト***]  
>>でライトモードになる。  

- #### クラウドクリップボード
>テキストや画像に対応していてあるデバイスでコピーしたURLを、他のデバイスで素早>く貼り付けて参照するといった事が可能
>
>(***クラウドクリップボード機能を利用する方法***)  
>>[***設定***]→[***システム***]→[***クリップボード***]  
>>でクラウドクリップボードが使える。

- #### WSL
>WSLはWindows Subsystem for Linaxの略で、WSLはWindows10のOS上でLinuxの実行環境を実現する[サブシステム](http://e-words.jp/w/%E3%82%B5%E3%83%96%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0.html)。  
これまで[Linuxエミュレーター](https://wikiwiki.jp/emula/Linux%28Emulator%29)だったのが今回のアップデートでWindows10に本物の[カーネル](https://ja.wikipedia.org/wiki/%E3%82%AB%E3%83%BC%E3%83%8D%E3%83%AB)を搭載した。それによって、Linuxの起動が早くなりメモリーの効率的な利用やパフォーマンスが向上することが期待される。
>
>(***インストールの方法***)
>
>>[***設定***]→[***アプリと機能***]→[***関連設定***]→[***プログラムの機能***]→[***Windowsの機能の有効化または無効化***]→[***Windows Subsystem for Linux***]  
>>でインストール完了