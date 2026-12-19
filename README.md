# VanMon ウェブアプリ

キャンピングカー電装モニター「VanMon」に Bluetooth でつなぎ、iPhone から値を見たり操作したりするページです。

- 開き方：Bluefy など Web Bluetooth に対応したブラウザで `https://pomesukelab.github.io/vanmon/` を開く（Safari では使えません）
- 初めての iPhone：VanMon の 設定 → 機器 →「新しい iPhone を登録する」を押してから 2 分以内に「接続」し、VanMon の画面に出る 6 桁を入力
- 操作（最大充電電流など）は確認画面を出してから送り、VanMon が書き込んで読み直した結果を表示します
- 画面は本体と同じ（ホーム・電池・充電器・インバーター・車内・設定）。iPhone を横にすると本体と同じ並びになります。すべて出るのは本体のファーム 0.6.0 以降で、それより前のファームでは出せる値だけを出します
- 画面だけ見るとき：`https://pomesukelab.github.io/vanmon/?demo`（本体のデモの値。命令は送りません）
