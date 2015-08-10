# LobiRec 動画一覧画面について

## 特集動画機能

v6.4.0から、特集動画を設定することで、任意のメタ情報をもった動画一覧へ遷移するバナーを表示することができるようになりました。

これにより、例えば時間限定のクエストなどのバナーを表示させ、そのクエストの攻略動画だけを表示するなどが可能になります。

例：「金曜日クエスト」のバナーを表示させた時
![](images/rec/event_movie.png)  

### メタデータの登録

この機能を使うためには事前にメタデータの登録時にidを設定しておく必要があります。

下記のページを参考に、メタデータを登録するように実装してください。


[メタデータへのex_idの登録](https://github.com/kayac/Lobi/wiki/Lobi-VideoMetaData#%E3%83%A1%E3%82%BF%E3%83%87%E3%83%BC%E3%82%BF%E3%81%B8%E3%81%AEex_id%E3%81%AE%E7%99%BB%E9%8C%B2)


### イベントの登録

メタデータとは別に、特集動画として表示するバナーを登録する必要があります。
登録には次の二つの方法があります。

1. developer.lobi.co のアプリ情報ページから登録する
2. APiを利用して登録する

#### アプリ情報ページから登録する

developer.lobi.coへアクセスし、アプリ情報ページを開きます。

REC機能がオンになっている場合、ページ上部のメニューに「イベント編集」というボタンが表示されます。
REC機能がオフになっている場合はオンにしてください。

イベント編集ボタンをクリックすると、イベント編集ページに遷移します。
ページに従って項目に入力したのち、保存ボタンを押せば登録が完了します。

#### APIを利用して登録する

下記のAPIを利用することで、イベントを登録することができます。

```
POST https://thanks.lobi.co/1/app_event
```

##### Request Parameters

```
client_secret: [Str] required アプリのclient_secret デベロッパーサイトのアプリ詳細ページに記載されています。
type         : [Str] required meta_key と同じ値
event_id     : [Str] required meta_key を登録するときに一緒に設定した id
title        : [Str] イベントタイトル。指定しない場合は表示時に対応するmetaのvalueを使用する。
image        : [multipart/form-data] required バナー用の画像データ。 1Mbyte以下の jpeg / png / gif 形式の画像データ
```

##### Response

```json
  {
    "success": "1"
  }
```