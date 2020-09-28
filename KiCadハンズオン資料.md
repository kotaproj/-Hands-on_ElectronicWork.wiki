# はじめに

- 本ページは、ラズパイ用の基板作成のハンズオン資料である
- 書いた人は、基板設計の専門家ではないので注意

# KiCadとは？

- オープンソースのプリント基板 CAD
- フリー版の機能制限がない
- 国内情報も充実


# 作業環境の構築

## KiCadのインストール

- [公式サイトのダウンロードページ](https://kicad-pcb.org/download/)より各OSに合わせたインストーラをダウンロードする
- 各OSにとって、インストールを実施する

## freeroutingのインストール

- https://github.com/freerouting/freerouting/releases
- 各OSにとって、インストールを実施する


# 作業の全体像

![s000](https://user-images.githubusercontent.com/59393206/94362648-d37c6880-00f7-11eb-879a-c4871d047a88.PNG)

※KiCad ことはじめより参照


# Lチカ基板をつくる


## プロジェクトを作成する

- プロジェクトを作成する（テンプレートからを選ぶ）
  - ![s001](https://user-images.githubusercontent.com/59393206/94362551-12f68500-00f7-11eb-86f1-4289486a5098.PNG)
- RaspberryPi - 40pin
  - ![s002](https://user-images.githubusercontent.com/59393206/94362584-6072f200-00f7-11eb-9512-4006b4c0e623.PNG)


## [Eeschema]回路をかく

- 部品を選んで、"LED"を選択する
  - ![s003](https://user-images.githubusercontent.com/59393206/94362897-489c6d80-00f9-11eb-8ed0-aa5924795858.PNG)
- LEDを配置する
  - ![s004](https://user-images.githubusercontent.com/59393206/94362899-49cd9a80-00f9-11eb-8412-eb491d574868.PNG)
- 部品を選んで、抵抗"R"を選択する
  - ![s005](https://user-images.githubusercontent.com/59393206/94362900-49cd9a80-00f9-11eb-898f-d0cc3b94d23e.PNG)
- 抵抗を配置して、結線をつかって接続する
  - ![s006](https://user-images.githubusercontent.com/59393206/94362902-4a663100-00f9-11eb-9a5d-f9e133cf51c4.PNG)
- GPIO25 -> LED -> R -> GNDをつなげる
  - ![s007](https://user-images.githubusercontent.com/59393206/94362903-4a663100-00f9-11eb-862c-444ea70b8668.PNG)

以上で、Lチカの回路図が完成

## [Eeschema]部品をアノテーションする

- アノテーションを実施する
  - ![s011](https://user-images.githubusercontent.com/59393206/94363279-12142200-00fc-11eb-9515-e73718e753be.PNG)
- LED, 抵抗にアノテーションされている
  - LED -> D1
  - R -> R1
  - ![s012](https://user-images.githubusercontent.com/59393206/94363298-412a9380-00fc-11eb-8ebf-0ce1f5348de6.PNG)
  - ※回路上の識別子となる


## [Eeschema]エレクトリカルルールをチェックする

- 電気ルールをチェックする
  - ![s020](https://user-images.githubusercontent.com/59393206/94363229-cf524a00-00fb-11eb-9393-d222de6b4ea2.PNG)
- 約30ぐらいのエラーが出る
  - 未接続のピンがある
    - 明示的に未接続フラグをつける
    - power flagフラグをつける
- 対応した回路が以下となる
  - ![s021](https://user-images.githubusercontent.com/59393206/94363231-d11c0d80-00fb-11eb-8e0e-3ba0afec05dd.PNG)



## [Eeschema]シンボルとフットプリントを関連付ける

- フットプリントと関連付けさせる（関連付けした状態）
  - ![s025a](https://user-images.githubusercontent.com/59393206/94363865-2bb76880-0100-11eb-898a-c612b76a542a.PNG)


## [Eeschema]ネットリストを作成する

- ネットリストを作成し、保存する
  - ![s030](https://user-images.githubusercontent.com/59393206/94363468-4805d600-00fd-11eb-8395-775f58b30e6a.PNG)

以上で、回路図の作成終わり



## [PcbNew]PCB画面に切り替える

- PCBNewレイアウトを起動する

## [PcbNew]ネットリストをロードする

- 保存したnetファイルをロードする
  - ![p001](https://user-images.githubusercontent.com/59393206/94364309-49d29800-0103-11eb-9f4a-86fd443de39d.PNG)
- ロードし、基板を更新する
  - ![p002](https://user-images.githubusercontent.com/59393206/94364311-4a6b2e80-0103-11eb-8df8-9b735919a66a.PNG)

## [PcbNew]部品を配置する

- 基板の物理位置を指定する(今回は適当)
  - ![p010](https://user-images.githubusercontent.com/59393206/94364312-4b03c500-0103-11eb-97e4-4de5e75b3c5b.PNG)

## [PcbNew]配線を行う

- DSNファイルを保存する
  - ![p015](https://user-images.githubusercontent.com/59393206/94364313-4b9c5b80-0103-11eb-9ae6-9530073487d2.PNG)
  - ![p016](https://user-images.githubusercontent.com/59393206/94364315-4b9c5b80-0103-11eb-8182-6c32a5072a0a.PNG)
- freeroutingにて、配置配線を行う
  - ![p017](https://user-images.githubusercontent.com/59393206/94364318-4c34f200-0103-11eb-9014-4c3298a99556.PNG)
  - ![p018](https://user-images.githubusercontent.com/59393206/94364319-4c34f200-0103-11eb-9661-246d0105bf3e.PNG)
  - ![p019](https://user-images.githubusercontent.com/59393206/94364320-4ccd8880-0103-11eb-8d4b-c30aa56da0af.PNG)
  - ![p020](https://user-images.githubusercontent.com/59393206/94364321-4d661f00-0103-11eb-9dd4-5e55bfd33cf9.PNG)
- 配線データをロードする
  - ![p021](https://user-images.githubusercontent.com/59393206/94364323-4d661f00-0103-11eb-88eb-5bf42065e342.PNG)
  - ![p022](https://user-images.githubusercontent.com/59393206/94364324-4dfeb580-0103-11eb-8811-68717d484860.PNG)
  - ![p023](https://user-images.githubusercontent.com/59393206/94364325-4dfeb580-0103-11eb-8aba-a8e3403360c5.PNG)
- データを確認にする
  - ![p024](https://user-images.githubusercontent.com/59393206/94364326-4e974c00-0103-11eb-83b8-292cc118c475.PNG)


# 参考サイト

- https://www.slideshare.net/soburi/kicad-53622272
- https://spiceman.jp/kicad/


