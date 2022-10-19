| 種類   | 説明 | 
|--------|--------|
| unicast address |IPv4のユニキャストと同じように、1対1の通信で利用されるアドレス.|
| multicast address |IPv4のマルチキャストと同じく、1対グループの通信で利用されるアドレス.|
| anycast address|IPv4にはないアドレス. マルチキャストと同じくグループ宛ての通信となるがグループに属する1つのインターフェースにパケットが到達すると、それ以上は配送されない|


- unicast addressの種類

| 種類   | 説明 | 
|--------|--------|
|リンク・ローカル・アドレス| 接頭部には、fe80::/10 が使用される. リンクローカルアドレス宛てのパケットは**ルーティングされない**。|
|グローバル・アドレス|接頭部の先頭は、2進数 001 が使用される|
|未指定アドレス| 未指定のアドレスは 0:0:0:0:0:0:0:0である. |
|デフォルトゲートウェイ|::/0 — デフォルトルートを表すアドレスである. IPv4における「0.0.0.0/0」に相当する.|
|ループバックアドレス|localhostアドレスである。::1/128  IPv4における「127.0.0.1/8」に相当する.|
|ユニークローカルアドレス| fd00::/8から始まる48ビットのプリフィックス（prefix）を持つ. **MACアドレスと時刻からおおよそ一意となる**IPv6アドレスを作成する.これらのアドレスは、IPv4のプライベートアドレス(10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16)に相当する。|

<img src="https://user-images.githubusercontent.com/22115777/120945658-d5adc100-c774-11eb-9db9-31548a57c7c8.png" width=50% height=50%>
<img src="https://user-images.githubusercontent.com/22115777/120964895-0145a100-c79f-11eb-84e1-e3495452b143.png" width=50% height=50%>
<img src="https://user-images.githubusercontent.com/22115777/120966115-bf1d5f00-c7a0-11eb-9b0d-922de8ae96e6.png" width=50% height=50%>
<img src="https://user-images.githubusercontent.com/22115777/120966182-d65c4c80-c7a0-11eb-8077-a892964630ab.png" width=50% height=50%>
<img src="https://user-images.githubusercontent.com/22115777/120966252-f429b180-c7a0-11eb-9168-ae16795730c0.png" width=50% height=50%>
