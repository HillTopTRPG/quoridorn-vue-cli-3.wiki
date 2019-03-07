### 設置上の仕様
|ブラウザ|Windows|Mac|OTHER|
----|----|----|----
|Google Chrome|◎|◎|△|
|FireFox|○|○|△|
|Safari|△|○|△|
|InternetExplorer|×|×|×|
|Edge|×|×|×|
|OTHER|△|△|△|

※ ◎：動作検証済み<br>
※ ○：仕様上推奨環境ではあるが、β版では動作検証してない<br>
※ ×：絶対動かない<br>
※ △：運が良ければ動くがサポート対象外<br>



### 配置方法
※ zipファイル版はドメイン以下のパスが固定です<br>
　→ 完成例：http://ドメイン/quoridorn/<br>
※ quoridorn.zipをダウンロードして使います

1. zipファイルを解凍
1. static/conf/connect.yaml にSkyWayのAPIキーを指定
→ APIキーの発行にはSkyWayへの新規登録が必要です
→ https://webrtc.ecl.ntt.com/signup.html?_ga=2.58176426.1432429186.1551940676-1597669442.1548399553
1. 自鯖のドメイン直下に「quoridorn」フォルダを作成
1. quoridornフォルダ直下に１で解凍したファイルを配置
   1. cssフォルダ
   1. imgフォルダ
   1. jsフォルダ
   1. staticフォルダ
   1. index.htmlファイル
1. http://ドメイン/quoridorn/ でアクセスできたら完成！

### お困りですか？
ブラウザは「Google Chrome」([ダウンロード](https://www.google.co.jp/chrome/?brand=CHBD&gclid=Cj0KCQiAn4PkBRCDARIsAGHmH3dDacecb4xSX16H2h5uFNMXxUn-1nbB4JXL9wO2mFQydJpIucCHSFQaAjC_EALw_wcB&gclsrc=aw.ds))を使って、再度試してみてください。
それでもダメであれば以下の情報を添えて、Twitterで開発者にダイレクトメッセージを送り付けてください。
* ご利用OS<br>
  ※ Windows, Mac, Linux程度で良いです<br>
  ※ サポート対象はWindow, Macですが相談は受けます
* ご利用ブラウザ<br>
  ※ これ大事
* 問題のURL<br>
  ※ 開発者側でもアクセスしてみて、ブラウザに出力されるエラーログを確認したいです<br>
  ※ もしURLを知らせたくない場合はGoogle　Chromeをお使いの上、以下の手順でエラーログを取得して教えてください
    * Windowsの場合<br>
      「F12」を押下
    * Macの場合<br>
      「option + command + i」を押下
    * 赤い字がエラーログです。<br>
      カラフルに装飾された文字は正常なログなので、「動くように設置をする」目的の上では無視して良いです。