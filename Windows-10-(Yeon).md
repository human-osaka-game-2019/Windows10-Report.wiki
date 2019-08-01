# Windows 10

## 開発コードネーム

Threshold 1: 2014. 09.~2015. 07.

[![Image from Gyazo](https://i.gyazo.com/eb7254ba2b2e18aad5afe08d2a726769.png)](https://gyazo.com/eb7254ba2b2e18aad5afe08d2a726769)

Threshold 2: 2015. 08.~2015. 11.

[![Image from Gyazo](https://i.gyazo.com/6eff82a1fc745ffdb9c98585fc7f095d.png)](https://gyazo.com/6eff82a1fc745ffdb9c98585fc7f095d)

Redstone 1: 2015. 12.~2016. 07.

[![Image from Gyazo](https://i.gyazo.com/75f5fe1a58e0dfa975468dc2e7a44faa.png)](https://gyazo.com/75f5fe1a58e0dfa975468dc2e7a44faa)

Redstone 2: 2016. 08.~2017. 03.

Redstone 3: 2017. 04.~2017. 10.

Redstone 4: 2017. 08.~2018. 04.

Redstone 5: 2018. 02.~2018. 10.

19H1: 2018. 07.~2019. 05.

[![Image from Gyazo](https://i.gyazo.com/ec30fdb740542e2c782ea5f88a47c1c2.png)](https://gyazo.com/ec30fdb740542e2c782ea5f88a47c1c2)

19H2: 2019. 05.~2019. 10.

20H1: 2019. 02.~2020. 04.

## フラットフォーム

x86 · AMD64 · ARMv7 · ARMv8

ARMv7 : MobileとIoT Coreだけ支援、一般デスクトップ製品群では支援しない

##  得意事項

Numbering Versionとして最後のVersion (Ex : Windows 11 のように新しいナンバーの新バージョンではなく、定期的にアップデート提供)

USBメモリの形式で発売された

Windows 7 のようにスタートメニューとスタートボタンが復活した

Windows 最後の　Mobile OS

## 最大支援メモリ

32 Bit : 最大 4 GB

64 Bit : 最大 6 TB ( GBではない、TBだ )

## Drive Partitioning

### Bios  

Drive Type: MBR 

システム予約: 549 MB 

メインパーティション: -549 MB

### UEFI

Drive Type: GPT 

リカバリー: 529 MB 

EFI: 100 MB 

MSR(予約): 16 MB 

メインパーティション: -645 MB

# システム要求仕様

## 32 Bit ( x86 )

### CPU

1GHz(Single Core)以上 (しかし、インストール時にはコア数に制限がない）

PAE、SSE2、NX(XD) bit　命令語支援必修

### RAM

1 GB 以上

### Disk 容量

16 GB 以上

### VGA

WDDM 1.0を支援する DirectX 9.0　以上、64 MB VRAM　以上の VGA

### Display

800 * 600 以上の解像度

### 入力装置など

WebCam、KeyBoard、Mouse、TouchScreen　など利用可能

## 64 bit ( x64 )

### CPU

1GHz(Single Core)以上 (しかし、インストール時にはコア数に制限がない）

PAE、SSE2、NX(XD) bit、CMPXCHG16B、PrefetchW、LAHF、SAHF 命令語支援必修

### RAM

2 GB 以上

### Disk 容量

32 GB 以上

### VGA

WDDM 1.0を支援する DirectX 9.0　以上、64 MB VRAM　以上の VGA

### Display

800 * 600 以上の解像度

### 入力装置など

WebCam、KeyBoard、Mouse、TouchScreen　など利用可能

## 利用可能VGA

### NVIDIA

公式支援 : GeForce 8 Series 以上 (DirectX 10.0 HardWare)

起動可能 : GeForce FX Series 以上 (DirectX 9.0a HardWare)

### AMD

公式支援 : Radeon HD 2000 Series 以上 (DirectX 10.0 HardWare)

起動可能 : Radeon 9800 / 9700 / 9600 / 9500 Series 以上 (DirectX 9.0 HardWare)

### Intel

公式支援 : IvyBridge基盤 CPU内装グラフィックのHD Graphics以上 (DirectX 11.0 HardWare)

起動可能 : GMA 950 以上 (DirectX 9.0 HardWare)

Intel Atom N270、N280、N450、D510　Modelも起動成功の事例がある

# 特徴的な部分

## Windows 10 Mobile

ARMv7 (32 Bit) と　ARMv8 (64 Bit)を利用するWindows PhoneのMobile OSである

## Windows 10 IoT Core

小型保安スマート装置として考案され、ARM CPU(ARMvX Series) を支援する

## UWP

[![Image from Gyazo](https://i.gyazo.com/48835b32b35648d6abe5a3083ff7f99e.png)](https://gyazo.com/48835b32b35648d6abe5a3083ff7f99e)

Windows 10　の一番重要な特徴の一つである「多様な製品群が一つのまとまっているフラットフォームを使う」同じ応用プログラムを多様な装置から使うことを目標としてUWP (Universal Windows Platform)が開発された。例えば、Windows Phoneと XBox Oneが DeskTop PCや Tablet PC用のWindows 10 OSと同じコードを使用する特徴を持っている。なので、上に述べたフラットフォームのどちらか一つだけを想定してアプリを制作しても他フラットフォームからUIだけをFixしてくれたら問題なくアプリが起動することである。開発コードネームで敷居を意味するThresholdはここから由来した。

### Windows Hello

Windows 10から導入された生体認証ログインサービスである。装置に装着されたセンサーを利用し、指紋、顔面認識で認証することができる。

### Windows Ink

Windows 10にSticker Note、White Board、Screen Sketch機能を追加し、いつでも個人の考えを書き、シェアが可能。さらに地図、MicroSoft Edge、Officeのようなアプリにも統合される。

# 内容


## [Build 10240] Ver.1507 / 10240.16384 (Threshold 1) [2014.9 ~ 2015.7]

1. MicroSoft Edge 搭載
2. Cortana 搭載
3. 強制的な　[Windows 自動　Update]

現在　Enterprise 2015 LTSB　だけ支援中

## [First Major Update] Ver.1511 / 10586.0 (Threshold 2) [2015.8 ~ 2015.11]

1. ストレージ空間詳細化
2. アプリの性能向上

2018.4.10　Update 支援終了

## [Anniversary Update] Ver.1607 / 14393.0 (Redstone 1) [2015.12 ~ 2016.7]

1. Xboxと連動向上
2. 保安強化
3. 日本語IME向上
4. WDDM 2.1適用
5. Windows Ink 搭載

現在　Enterprise 2016 LTSB　と CloverTrail Atom CPUを搭載している一部機器だけ支援中

支援は 2026.10.13 終了

## [Creators Update] Ver.1703 / 15063.0 (Redstone 2) [2016.7 ~ 2017.3]

1. ゲームモード / Night モード　追加
2. Paint 3D 追加
3. Temporary File などを自動で消去してくれるStorage Sense機能追加
4. Internet Explorer から Edge へ移動が可能

現在　支援終了

## [Fall Creators Update] Ver.1709 / 16299.15 (Redstone 3) [2017.3 ~ 2017.9]

1. Task ManagerのPerfomance GraphにGPU項目追加
2. ソーシャル機能向上
3. Windows StoreからMicroSoft Storeへ変更

現在　支援中　（安定性に問題があり、バグが多き発生しているという評判）

## [April 2018 Update] Ver.1803 / 17133.1　→　17134.1 (Redstone 4) [2017.7 ~ 2018.4]

1. Bluetooth 支援改善
2. Home Group / Game Library 削除
3. 作業のTime Line追加

ファストリングバージョン（事前配布バージョン）であったが17133.1が脱落し17134.1でRelease

## [October 2018 Update] Ver.1809 / 17763.1 (Redstone 5) [2018.2 ~ 2018.10]

1. Dark Mode 追加
2. 新しいCaptureアプリ [Capture & Sketch] 追加
3. Print Screen キーカスタム可能
4. 新しいクラウドクリップボード追加
5. 改善されたゲームバー

アップデートを行った後、すべての資料が削除される致命的なバグがあった

## [May 2019 Update] Ver.1903 / 18362.1 (19H1) [2018.7 ~ 2019.4]

1. 基本デスクトップ画面変更
2. 明るいテーマ支援
3. Windows Sandbox 追加 (64Bit Pro以上のEditionに限る)
4. 一部の基本アプリが削除可能
5. Update設置時間を自動で調整できるよう変更
6. Updateの遅延が設定可能に変更
7. 画面の明るさをスライドバーで調整可能
8. Windows SearchとCortanaが分離される
9. Task Managerの基本表示Tab設定可能
10. WPA3支援

## 現在Version [19H2] / [20H1]

# 内容


# x86 / ARM

## Windows 10 Home

個人用PC、タブレットのための一番基本的なデスクトップ用OS製品

支援終了のWindows 7 Home Premium、Windows 8、8.1はこの製品にアップグレードされる

RAMの認識が64Bit基準、128GBまで可能であるため128GBを超えるRAMを使用する場合

Windows 10 Proを使用するべきである

## Windows 10 Pro

Homeの基本機能とアプリ以外に事業体用Windows Update機能を追加に支援する

Windows 7 Pro、Ultimate、Windows 8 Pro、8.1 Proはこの製品にアップグレードされる

RAMの認識が64Bit基準、2TBまで可能

## Windows 10 Pro For Workstations

## Windows 10 S

Windows Surface LapTopと共に公開されたバージョン、基本搭載用の量産バージョンである

## Windows 10 Enterprise

ボリュームライセンス持ちの人々のための製品である

## Windows 10 Enterprise LTSB/LTSC

OS Updateによる環境変化に敏感な企業、産業装備のためのバージョン

主に保安Updateのみ支援する(Update規模を最小化)

## Windows 10 China Government Edition

共産国である中国内規制を考慮したバージョン

## Windows 10 Education

教育機関用製品で、Academic Volume Licenseを通じて利用可能

MSから大学生たちに無料で提供している

[韓国のMS Event Page](https://event.eventservice.co.kr/microsoft/2017/00/web/0223_win10.html)

## Windows 10 Pro Education

# Tablet / Mobile

## Windows 10 Mobile

スマートフォンや小型タブレットのためのOS製品

現在はUpdate支援終了のため、今後のOSはAndroid OSに移るという展望がある

## Windows 10 Mobile Enterprise

# IoT

## Windows 10 IoT Core

## Windows 10 IoT Core Pro

## Windows 10 IoT Enterprise

## Windows 10 IoT Mobile Enterprise

#　感想

## Yeon's Commentate

実は私にとってWindowsは3.1から接したことがある、馴染んでるはずのOSであるが、
その当時は５、６歳の時であったためにお父さんが教えてくれた操作方法しか知らなかった。
それから約、２０年を超えて今のWindows 10に至るが、昔のOSと比べたら確かに
すごくきれいに、素早く、便利になったと思う。さすが、人が成長してきた間、
OSもともに成長してきた気が誰よりも体感しやすいポジションの世代だと思う。
まだ、プログラミングをしながら触ってない領域が（こっちの方がはるかに多いけれど）
多く存在する。自分がこれから仕事をしながら触ることがあるかどうかわからないが、
機会があればぜひ、おれの手で何か便利な機能を作り上げることも楽しいことになると
思う。