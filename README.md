## Qiita記事連動ファイル

ごちゃごちゃしてきたので色々整理してみました。

### リポジトリについて
* Qitta記事で利用しているデータやipynbファイルをおいてあります。
* notebooks: 記事連動のコード
* data: 利用しているデータ
* tokenizer: 利用しているトークナイザー
* model: 学習済みモデル
* data, tokenizer, modelディレクトリは必要に応じて位置を変更してください
* 必要に応じてご利用ください。

### 注意
* 一部のデータは演習用で架空のものとなります。

### ライセンス
* aiueo.npz : [独立行政法人産業技術総合研究所のETL文字データベース](http://etlcdb.db.aist.go.jp/)を利用させていただきました。「あ・い・う・え・お」の５種類の画像を抽出しMNISTと対応させるべく28x28サイズに縮小したものを利用しています。ライセンスはELT文字データベースに従います。
* lion.jpg :  [正面から見たライオンの写真素材フリー](https://www.kenpo21.com/large/zoo24_jpg.html)を利用しています。
* それ以外のデータセット：**CC BY 4.0**
* minatoku_gomi.csv : 出典：港区オープンデータカタログサイト[港区のごみ収集量【速報値】](https://opendata.city.minato.tokyo.jp/dataset/gomishushu)から、ごみの種類（可燃ごみ、不燃ごみ、粗大ごみ、管路収集）と月データに抽出加工して作成


### 解説記事
* sample_01.ipynb : [回帰分析](https://qiita.com/AzukiImo/items/d38f095f098607c32720)
* sample_02.ipynb : [回帰分析・非線形化](https://qiita.com/AzukiImo/items/1f1497e5c52668147461)
* sample_03.ipynb : [分類問題・ラーメン](https://qiita.com/AzukiImo/items/01b348f5beb3d2979d44)
* sample_04.ipynb : [分類問題・CNN](https://qiita.com/AzukiImo/items/460880e1555ed93e347c)
* sample_04_5.ipynb : [分類問題・可視化](https://qiita.com/AzukiImo/items/16e33d56fc1611c23a94)
* sample_05.ipynb : [分類問題・CNN+プーリング層](https://qiita.com/AzukiImo/items/4a2fb395b769d6bc9f3c)
* sample_06.ipynb : [中間層特徴量の抽出](https://qiita.com/AzukiImo/items/c19bc36a613a6f1caf00)
* sample_07.ipynb : [VGG16での特徴量の抽出](https://qiita.com/AzukiImo/items/63c491683ed52927f909)
* sample_08.ipynb : [時系列・LSTM](https://qiita.com/AzukiImo/items/516513f79d4612387418)
* sample_09.ipynb : [時系列・LSTM２](https://qiita.com/AzukiImo/items/e04318b6845aa609be8f)
* sample_10_08.ipynb : [時系列・指標計算(8回モデル)](https://qiita.com/AzukiImo/items/414ef051bc913939e44f)
* sample_10_09.ipynb : [時系列・指標計算(9回モデル)](https://qiita.com/AzukiImo/items/414ef051bc913939e44f)
* sample_11.ipynb : [時系列・系列変換](https://qiita.com/AzukiImo/items/d2b184c43079d7d26c70)
* sample_12_5.ipynb : [音楽データ](https://qiita.com/AzukiImo/items/e2bf64323d31ee50e389)
* sample_13.ipynb : [音楽ジャンル分類01](https://qiita.com/AzukiImo/items/91f72842beafda7a0cd0)
* sample_14.ipynb : [音楽ジャンル分類02](https://qiita.com/AzukiImo/items/86a35c7645aa3a35fa41)
* sample_16.ipynb : [時系列・因果畳み込み](https://qiita.com/AzukiImo/items/521925e1fd92664a4f38)
* sample_17.ipynb : [分位点回帰](https://qiita.com/AzukiImo/items/95eaf3c924c842da85b9)
* sample_18.ipynb : [分位点回帰・時系列](https://qiita.com/AzukiImo/items/95eaf3c924c842da85b9)
* sample_20.ipynb : [テキスト分類１・CNN](https://qiita.com/AzukiImo/items/7edeef35386324decf4e)
* sample_21.ipynb : [テキスト分類２・Conv1d](https://qiita.com/AzukiImo/items/99ad3e952dec412e4412)
* sample_22.ipynb : [テキスト分類３・Transformer](https://qiita.com/AzukiImo/items/ba5a83cc16a65759089e)
* sample_22_5.ipynb : [MultiHeadAttention](https://qiita.com/AzukiImo/items/4f65491d8710caf4f226)
* sample_23.ipynb : [テキスト分類４・Attention Weightsの可視化](https://qiita.com/AzukiImo/items/dbb2119f19369ad99457)
* sample_24.ipynb : [マルチラベル分類](https://qiita.com/AzukiImo/items/81358c1011bccb35043c)
* sample_25.ipynb : [トークナイズ編・BPE](https://qiita.com/AzukiImo/items/6484216c6f08cd9ff418)
* sample_26.ipynb : [トークナイズ編・word piece](https://qiita.com/AzukiImo/items/2e2b2a342cf35510f916)
* sample_27.ipynb : [トークナイズ編・unigram language model](https://qiita.com/AzukiImo/items/b022bf3f64e92e0d547a)
* sample_29.ipynb : [BERTタイプ編・マスク化](https://qiita.com/AzukiImo/items/ce9736df44eb5ead6c62) 
* sample_30.ipynb : [BERTタイプ編・モデル](https://qiita.com/AzukiImo/items/85a174948ae2541da425)
* sample_31.ipynb : [BERTタイプ編・事前学習](https://qiita.com/AzukiImo/items/9d1356ebfacf6ba13511)
* sample_32.ipynb : [BERTタイプ編・転移学習](https://qiita.com/AzukiImo/items/ce90cd98ca7b09bb6ba9)
* sample_33.ipynb : [Datasetクラスのカスタマイズ](https://qiita.com/AzukiImo/items/1a051a5c6f1d0296f4ed)
* sample_34.ipynb : [DataLoaderの使い方](https://qiita.com/AzukiImo/items/28e5e3c3731c28a58e56)
* sample_35.ipynb : [可変長のテキスト分類](https://qiita.com/AzukiImo/items/932a2ee8a6d6dddc978c)
* sample_36.ipynb：[可変長データでのBERT事前学習](https://qiita.com/AzukiImo/items/025a1dffe51413c3194c)
* sample_37.ipynb: [DataCollatorWithPadding](https://qiita.com/AzukiImo/items/cc51267d9cb3fe66f70b)
* sample_38.ipynb: [GPTタイプ編・事前学習](https://qiita.com/AzukiImo/items/abae2755cf284a85366d)
* sample_39.ipynb: [GPTタイプ編・分類問題](https://qiita.com/AzukiImo/items/b2bd93c4592a41e32f41)
* sample_40.ipynb: [GPTタイプ編・指示チューニング](https://qiita.com/AzukiImo/items/224932fb4ec3c9ed21d4)
* sample_41.ipynb: [GPTタイプ編・事前学習２/Transformer実装](https://qiita.com/AzukiImo/items/bca5d230ebfd9c406d2a)
* sample_42.ipynb: [Llama化編・RMSNorm・SwiGLU](https://qiita.com/AzukiImo/items/657dbf034d64134b98ac)
* sample_43.ipynb: [Llama化編・動的KVキャッシュ](https://qiita.com/AzukiImo/items/e7b06ea544eb17424409)
* sample_44.ipynb: [Llama化編・静的KVキャッシュ](https://qiita.com/AzukiImo/items/00fae5c65fc177929ef7)
* sample_45.ipynb: [Llama化編・RoPE](https://qiita.com/AzukiImo/items/50f357fd863e5693e479)
* sample_46.ipynb: [Llama化編・RoPE+KVキャッシュ](https://qiita.com/AzukiImo/items/93182f211d30be0a01f3)

## Content
### About this Repository
* This repository contains data and ipynb files used in Qiita articles.Please use them as needed.

### Note
* The data is for practice purposes and is fictional.

### License
* aiueo.npz : [ETL character database](http://etlcdb.db.aist.go.jp/) was used. Five images of “A, I, U, E, O” are extracted and scaled down to 28x28 size to correspond to MNIST. The license is in accordance with the ELT Character Database.
* lion.jpg : [free stock photo of a lion from the front](https://www.kenpo21.com/large/zoo24_jpg.html).
* other datasets : **CC BY 4.0**
* minatoku_gomi.csv : Created by extracting and processing waste types (combustible waste, non-combustible waste, bulky waste, pipeline collection) and monthly data from "Minato-ku Waste Collection Volume [Preliminary Figures]" on the Minato-ku Open Data Catalog Site


