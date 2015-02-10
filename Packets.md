Packet Messages
=====================

## Outgoing messages
- `entry {username: string}`
`username`という表示名でゲーム参加申請する．

- `start {}`
ゲーム開始申請を送る．このあとサーバーから`start`を受けとるまでは実際にスタートしない．
このメッセージは部屋マスターのみが送ることができる．

- `type {solved: int}`
タイピングする度に送る．パラメータ`solved`は何文字目まで売ったかという情報．
これだけをサーバーに送る