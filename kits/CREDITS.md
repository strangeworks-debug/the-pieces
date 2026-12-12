# ドラムの音のセット：出典とライセンス

the pieces. に入っている「ドラムの音のセット」は、すべて次の音源から選んで加工したものです。

| 項目 | 内容 |
|---|---|
| 音源 | Virtuosity Drums（Versilian Studios と Karoryfer Samples、演奏 Austin McMahon、録音 Virtuosity Musical Instruments, Boston） |
| 入手先 | https://github.com/sfzinstruments/virtuosity_drums （コミット 9f04cf9a734527edfbb0a4eee1f674e45bbf71bc） |
| ライセンス | CC0 1.0 Universal（パブリックドメイン。改変・再配布・商用利用に許諾も表記も不要） |
| ライセンス本文 | https://github.com/sfzinstruments/virtuosity_drums/blob/9f04cf9a734527edfbb0a4eee1f674e45bbf71bc/LICENSE |

CC0 なので表記の義務はありませんが、感謝と記録のために残しています。

## セットと使ったマイク位置

| セット | フォルダ | 元のマイク位置 |
|---|---|---|
| ブーンバップ（部屋鳴り） | kits/boombap | room |
| ローファイ | kits/lofi | lofi |
| タイト（近め） | kits/tight | mid |
| パーカッション | kits/perc | perc/close |

## 加工の内容

- モノラル・44.1kHz・16bit の WAV に変換
- 頭の無音を切り、音の長さを0.4〜2.6秒に切りそろえ、終わりを短くフェード
- 1音ずつ、いちばん大きいところが -1dB になるように音量をそろえた

1音ずつの元ファイルは kits/sources.json に記録しています。
