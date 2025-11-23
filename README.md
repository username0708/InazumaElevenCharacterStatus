## 概要
「イナズマイレブン 英雄たちのヴィクトリーロード」のキャラクターのステータスをパターン分けしました。

データは[inagle](https://zukan.inazuma.jp/)から収集しました。（更新 : 2025/11/22）<br>
[inagle](https://zukan.inazuma.jp/)の情報が更新され次第、こちらも更新予定です。


## データ
### dataフォルダ
[inagle](https://zukan.inazuma.jp/)から収集したデータが格納されています。
ポジションごとに、ニックネームと属性、各種ステータスをcsvファイルに保存しています。

### status_patternフォルダ
次のデータが保存されています。
- {ポジション名}_with_pattern.csv : 選手の各ステータスとどのステータスパターンに属するか
- {ポジション名}_status_pattern.csv : パターンごとのステータス内訳
- {ポジション名}_status_effects.csv : パターンごとのステータス内訳と、ステータスをもとに計算した各種AT・DF、KPなど
    + 各種AT・DF、KPの計算は関連パラメータの数値を単純に加算することで計算しています。<br>そのため、実際の計算方法とは異なる可能性があります。


## Notebook
ipynbファイルでは、それぞれ次の操作を行えます。
- scrape_chara_data.ipynb : [inagle](https://zukan.inazuma.jp/)からデータをスクレイピングします。サイトの負荷を避けるため、**無闇な実行は行わないでください。**
- assign_status_pattern.ipynb : 選手がどのステータスパターンに属するか求め、{ポジション名}_with_pattern.csvファイルに保存します。また、ステータスパターンごとのステータス内訳を{ポジション名}_status_pattern.csvに保存します。
- calc_ATDF.ipynb : ステータスパターンごとに、各種AT・DF、KPを計算し、{ポジション名}_status_effects.csvに保存します。
- sarch_chara_by_pattern : ポジションごとに、どの選手がどのステータスパターンに属するか調べることができます。


## 最後に
より良い「イナズマイレブン 英雄たちのヴィクトリーロード」ライフを祈っています。<br>
*サッカーやろうぜ！！*