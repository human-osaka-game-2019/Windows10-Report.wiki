# Windows10について #
## アップデート ##
**Windowsのアップデートの種類**
* Release (10.0)
  
* November Update(1511) 
   
>リモートサーバ管理ツールが公開された。  
* Anniversary Update(1607)
  
* Creators Update(1703) 
   
>ゲーマーにとって嬉しかったアップデート。  
>Windows10はリリース当初よりゲーム類の動作が重かった。  
>しかし、このアップデートによってそれが解消された。  
>fpsがよりでたりプチフリーズがなくなったりした神アプデ。  
* Fall Creators Update(1709)
  
>クリエイターよりのアップデート。  
>タスクマネージャーにおいてGPU使用率が見れるようになった。  
>ベータ版だったBach機能を名前を変えて「WSL」という名前で正式リリース。
* April 2018 Update(1803)  
  
>当初リリースするにあたって予定されていた日時にリリースするはずだったが  
>直前で重大なバグが見つかってしまいリリースが遅れた。  
>4月中にリリースするはずが5月になるのではと噂されたがぎりぎり4月中にリリースできた。  
>作業を遡れるタイムライン機能が追加。
* October 2018 Update(1809)
  
* May 2019 Update(1903)  
  
>今回のアップデート。
---
## バージョン番号、ビルド番号 ##
### バージョン番号とは ###
>バージョンとはラテン語で「転換」の意味がある。  
>これはソフトウェアなどがリリースされてからアップデート
>されるたびに変わる番号である。  
>最初の正式リリースでは「1.0」を付け、そのあと
>メジャーバージョンとマイナーバージョンの数字が
>増えていく。  
>メジャーバージョンとはシステムに大きな変更があったときに変わる番号である。  
>マイナーバージョンとはシステムに小さな変更があったときに変わる番号である。  
### ビルド番号とは ###
>プログラムにおいて実行ファイルを生成することをビルドというがビルドされた  
>実行プログラムを識別するために付けられた番号である。
### 自分が使っているPCのバージョン、ビルド番号  ###
>Window10 HOME(ver.1903 build.18362.145)  
![CurrentVersion](https://github.com/KazumaOhura/PictureBox/blob/master/Windows10/version.png "Cversion")
---
## 用語 ##
* InsiderPreviewって何？  
  
>現在開発中のバージョンをインストールできる機能。
>しかし、これにはリスクもあり開発中のバージョンなのでバグがあったりする可能性もある。  
* SandBoxって何？  
  
>SandBoxとは、信頼できないソフトや危険性のあるソフトを
>システムに危害を加えない領域で実行できるデスクトップ環境のことである。
>SandBoxはセキュリティ用語として「砂場」を意味し、子供は砂場の中では自由に遊んでよいが  
>砂場の外では遊んではいけないという考えを用いたもの。
* WSLって何？  
  
>WSLとはWindows Subsystem for Linuxの略。  
>この機能はVM(仮想マシン)を用いてWindows上で  
>Linuxカーネルを動作させることができるものである。  
>Linuxの実行ファイルをWindowsでも実行できるようになる機能。  

### 実際に導入してみた ###
![WSL](https://github.com/KazumaOhura/PictureBox/blob/master/Windows10/WSL.png "WSL")
---
## Windowsのエディションについて ##
### 様々なエディション ###
* HOME
* Pro
* Enterprise
* Education
* Mobile
* Mobile Enterprise
* IoT Core  
Windows10だけでこれだけの種類がある。
## それぞれのエディションの詳細について ##
### HOME ###
>このエディションはこれは一般・個人・家庭向けのエディションで機能としてはプライベートで普段よく使う機能だけが入っている。  
>リモートデスクトップやドメイン参加など使えない機能が多々ある。  
>特にWindowsUpdateの自動更新の無効化はHOMEではできないのでWindowsUpdateが来ると自動的にアップデートが適用される。
### Pro ###
* 無印
>>このエディションは無印は企業向けのエディションになる。  
>>HOMEよりも機能が多く、セキュリティなどが強化されている。
* Windows10 S
>>このエディションは無印の簡易バージョンである。  
>>セキュリティが厳しくMicrosoftStoreからしかアプリがダウンロードできなかったり既定のブラウザーとしてMicrosoftEdgeしか使えないなどの制限がある。  
>>※2018年4月にWindows10(Sモード)と名称が変わり、いつでも通常版のWindows10 Proに変更することが可能になった。
### Enterprise ###
>このエディションは大企業用のエディションになる。  
>個人で買うことはできない。業務用ライセンスなので複数購入が前提となる。  
>このエディションはProよりもより多い機能を備えている。  
>Proの備えている機能をすべて備え、かつEnterpriseだけの機能も多々ある。
* Enterprise　LTSB
>>このエディションはEnterpriseエディションのミッションクリティカルなシステム向けのエディション。  
>>ミッションクリティカルとは業務に必要不可欠な要素のこと。
### Education ###
>このエディションは学生・教師向けのエディションである。  
>学校法人のためのエディションであり、購入するには複数購入を条件とし、さらに学校法人であるための証明が必要である。
>ProEducationはProベースのエディションであり無印はEnterpriseベースのエディションになる。  
>使える機能はベースになるエディションと同じ。  
### Mobile ###
>このエディションはモバイル端末のエディションで、スマートフォン向けである。  
* Mobile　Enterprise
>>これは上記Mobileの企業向けのエディションである。  
### IoT Core ###
>このエディションは組み込み機器向けのエディション。 

---
## 所感 ##  
今回のレポートで、いくつかのものが得られた。  
例えばSandBoxについてはPro版以上限定だがこのSandBoxによりゲーム開発だけでなく様々なアプリケーション開発において安全性などが保障されるため役に立つと思う。  
また、WSLに関しては個人的にLinuxを触る観点から興味があったり得したりと良いことである。
特にLinuxのカーネルについては以前のBetaバージョンよりもよりダイレクトになっており扱いやすくなったり本来のLinuxカーネルのように扱える点がとても魅力的である。  
InsiderPreviewに関しては存在そのものは昔から知っていたが中々リスクのあるサービスなので手を付けにくい。  
しかし、今後プログラマとして生活するうえでは避けては通れない道であり、手を出さなければいけない場面が予想されるため、今のうちから深堀りするのが良いと思う。  
その他、Windows10のメジャーアップデートに関してはWindows10がリリースされてからWindows10を使っているから何となく機能などは知っているつもりだったがそれでもやはりまだ知らないことや意外とサポートされたのが途中からの機能などがあって驚いた。  
今後のWindows10のアップデートにも期待したい。

---
  
## 参考Webページ ##  
[WindowsUpdate](https://boxil.jp/beyond/a5220/)  
[VersionNumber&BuildNumber1](https://pcinformation.info/windows/version-build-difference.html)  
[VersionNumber&BuildNumber2](https://www.atmarkit.co.jp/icd/root/69/65528369.html)  
[InsiserPreview](https://insider.windows.com/ja-jp/about-windows-insider-program/)  
[SandBox](https://forest.watch.impress.co.jp/docs/news/1159349.html)  
[WSL](https://www.buildinsider.net/enterprise/wsl/01)  
[WindowsEdition](https://www.pc-koubou.jp/magazine/26)  
