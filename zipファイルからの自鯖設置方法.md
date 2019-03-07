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
* OSは何をお使いでしょうか
  * QuoridornはWindows, macOS(Mac)を想定しています
  * Linuxで動かした有志の存在は確認していますが、開発者が持っていない環境のためサポート対象外です
* ブラウザは何をお使いでしょうか
  * 仕様上はChrome, FireFox, Safariに対応する予定ですが、ベータ版は開発途上のため、Chrome以外では動作保証できていません
  * 問題が発生している場合はChromeを使ってみてください
* 問題が発生しているURLを教えてください
  * ブラウザに出力されているログを確認できれば原因が特定できる可能性があります
  * TwitterのDMで良いので、URLを送りつけてください（ID:HillTop_TRPG）
  * もしURLを開発者に知らせたくない場合は、以下の手順でログを確認し、内容を送り付けてください
    * Windowsの場合<br>
      「F12」を押下
    * Macの場合<br>
      「option + command + i」を押下
  * 赤い字がエラーログです。<br>
      カラフルに装飾された文字は正常なログなので、「動くように設置をする」目的の上では無視して良いです。