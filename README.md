# SoraYomi-3ds

> **準備中 (WIP)**
> ソースコード・CIA・ビルド用ファイルは順次アップロード予定です。以下の内容は予定を含みます。

ニンテンドー3DS用の天気予報アプリです。
[Open-Meteo](https://open-meteo.com/) のAPIから天気を取得し、上画面に現在の天気、下画面に7日間の週間予報を表示します。

- 上画面: 都市名・天気アイコン・現在の気温・天気・湿度・風速
- 下画面: 7日間の天気アイコン、天気名、最高/最低気温
- 日本語表示(3DS本体の日本語システムフォントを使用)

## 対応都市

| 都市 | 表示名 |
| --- | --- |
| Tokyo | 東京 |
| Osaka | 大阪 |
| Nagoya | 名古屋 |
| Sapporo | 札幌 |
| Fukuoka | 福岡 |

都市は `main.c` の `cities[]` に緯度・経度を追加すれば増やせます。

## 操作方法

| ボタン | 動作 |
| --- | --- |
| 十字キー 左 / 右 | 都市の切り替え(切り替えるたびに再取得) |
| START | アプリを終了 |

## 必要なもの

- Homebrew Launcher が動作するニンテンドー3DS(CFW導入済み)
- Wi-Fi 接続環境

## インストール

### CIA(ホームメニューにインストール)

1. `.cia` をダウンロードして、SDカードに入れます。
2. [FBI](https://github.com/lifehackerhansol/FBI) などのCIAインストーラーでインストールします。
3. ホームメニューのアイコンから起動します。

### 3dsx(Homebrew Launcher から起動)

1. `.3dsx` をSDカードの `/3ds/` フォルダにコピーします。
2. Homebrew Launcher から起動します。

## フォルダ構成

```
.
├── source/    ソースコード (main.c)
├── gfx/       天気アイコンの元画像と weather.t3s
├── romfs/     アプリに同梱するファイル (ビルド時に weather.t3x が入る)
├── Makefile
└── SoraYomi.cia
```

## ビルド方法

### 必要な環境

- [devkitPro](https://devkitpro.org/) (devkitARM)
- libctru / citro2d / citro3d
- tex3ds(アイコン画像を `.t3x` に変換するために使用)

```sh
sudo dkp-pacman -S 3ds-dev
```

### ビルド

```sh
make
```

ビルドに成功すると `.3dsx` が生成されます。

### アイコン画像

天気アイコンは `gfx/weather.t3s` に書いた順番でスプライトシートにまとめられ、`romfs:/gfx/weather.t3x` として読み込まれます。
**画像の並び順は、`main.c` の `ICON_*` の順番と一致させてください。**

| 番号 | 定数 | 対応する天気 |
| --- | --- | --- |
| 0 | `ICON_SUNNY` | 晴れ |
| 1 | `ICON_PARTLY` | 晴れ時々曇り |
| 2 | `ICON_CLOUDY` | 曇り |
| 3 | `ICON_FOG` | 霧 |
| 4 | `ICON_RAIN` | 雨・霧雨 |
| 5 | `ICON_SHOWERS` | にわか雨 |
| 6 | `ICON_SNOW` | 雪・にわか雪 |
| 7 | `ICON_THUNDER` | 雷雨 |
| 8 | `ICON_UNKNOWN` | 不明 |

## 仕組み

1. `httpc` で Open-Meteo の Forecast API にHTTPリクエストを送ります。
   - 取得項目(現在): `temperature_2m`, `weather_code`, `relative_humidity_2m`, `wind_speed_10m`
   - 取得項目(日別): `weather_code`, `temperature_2m_max`, `temperature_2m_min`
   - タイムゾーンは `Asia/Tokyo`、予報は7日間
2. 返ってきたJSONを軽量な文字列検索(`strstr` + `sscanf`)で解析します。外部のJSONライブラリは使っていません。
3. WMOの `weather_code` を日本語の天気名とアイコンに変換します。
4. citro2d で上下の画面に描画します。

### 天気コードの対応

| weather_code | 表示 |
| --- | --- |
| 0 | 晴れ |
| 1, 2 | 晴れ時々曇り |
| 3 | 曇り |
| 45–48 | 霧 |
| 51–57 | 霧雨 |
| 61–67 | 雨 |
| 71–77 | 雪 |
| 80–82 | にわか雨 |
| 85–86 | にわか雪 |
| 95–99 | 雷雨 |
| 上記以外 | 不明 |

## トラブルシューティング

| 表示 | 原因と対処 |
| --- | --- |
| `httpcInit failed` | ネットワーク機能の初期化に失敗しています。本体のWi-Fi設定を確認してください。 |
| `OpenContext failed` / `BeginRequest failed` | 通信の開始に失敗しています。Wi-Fiの接続状態を確認してください。 |
| `HTTP status error` | APIがエラーを返しました。時間をおいて再度お試しください。 |
| `Parse error (current)` | レスポンスの解析に失敗しました。API仕様が変わった可能性があります。 |
| アイコンが表示されない | `romfs` に `gfx/weather.t3x` が含まれているか確認してください。 |

## 使用ライブラリ・データ

- [libctru](https://github.com/devkitPro/libctru) / [citro2d](https://github.com/devkitPro/citro2d) / [citro3d](https://github.com/devkitPro/citro3d)
- 天気データ: [Open-Meteo](https://open-meteo.com/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
  Open-Meteo の無料APIは非商用利用向けです。利用条件は公式サイトをご確認ください。

## ライセンス

未定(決まり次第追記します)
