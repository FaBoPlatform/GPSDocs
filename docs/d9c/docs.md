# NEO-D9シリーズ

## NEO-D9シリーズについて

u-blox NEO-D9シリーズ は、衛星経由で配信される高精度補正データ（センチメートル級補正）を受信するためのモジュールシリーズです。
受信した補正信号を復号し、u-blox の高精度GNSSモジュール（例：ZED-F9P や NEO-F9P/F9S）へ出力することで、センチメートル級の測位精度を実現できます。

| 型番 | Datasheet |
|:--|:--|
| NEO-D9S | [NEO-D9S-00A_DataSheet_UBX-21008859](https://content.u-blox.com/sites/default/files/NEO-D9S-00A_DataSheet_UBX-21008859.pdf)|
| NEO-D9C | [NEO-D9C-00B_DataSheet_UBX-17053092](https://content.u-blox.com/sites/default/files/NEO-D9C-00B_DataSheet_UBX-17053092.pdf) |

| 型番 | 対応バンド / 受信帯域 | 主な用途・補正サービス | 備考  |
| :---------- | :--------------------------------------------------------------- | :-------------------------------------------------- | :-------------------------------------------------------------- |
| **NEO-D9S** | **1525 MHz ～ 1559 MHz**   | Lバンド衛星補正放送（例：PointPerfect、TerraStar、Trimble RTX など） | Lバンド衛星通信に対応し、世界各地の補正サービスを受信可能。CLAS (L6) は非対応。  |
| **NEO-D9C** | **1227.60 MHz ± 5 MHz（L2C）**<br>**1278.75 MHz ± 5 MHz（L6D/L6E）** | QZSS みちびきの CLAS (L6D) および MADOCA (L6E) | 日本の準天頂衛星 QZSS が送信する L6 帯 CLAS/MADOCA 信号を受信する専用設計。Lバンド衛星補正には非対応。 |

## CLASとは？

CLAS（Centimeter-Level Augmentation Service） は、日本の準天頂衛星システム（QZSS、通称「みちびき」）が提供する高精度測位補強サービスです。
衛星から無料で放送されるセンチメートル級の補正データを受信することで、地上のGNSS受信機が センチメートル級の測位精度 を達成できます。

CLASでは、衛星から配信される SSR（State Space Representation）形式 の補正情報を受信し、受信機側で OSR（Observation Space Representation） に変換してPPP-RTK演算を行うことで高精度化を実現します。CLASの補正信号は L6帯（1278.75 MHz） にて送信されており、u-blox製モジュールでは NEO-D9C がこれに対応しています。

## まとめ

NEO-D9Cが、国内では利用可能で、CLASに対応しており、F9Sとの組合せで、センチメートル級の測位精度を実現できます。

| 特徴     | NEO-D9S                                   | NEO-D9C                          |
| :----- | :---------------------------------------- | :------------------------------- |
| 対応帯域   | Lバンド（1525–1559 MHz）                       | L2C/L6帯（1227.60 MHz・1278.75 MHz） |
| 対応補正方式 | グローバルPPP／SSR補正（TerraStar, PointPerfect 等） | QZSS CLAS・MADOCA                 |
| 対応地域   | 欧州・北米・グローバル                               | 日本国内                             |
| CLAS対応 | ✕                                         | ◎                                |

