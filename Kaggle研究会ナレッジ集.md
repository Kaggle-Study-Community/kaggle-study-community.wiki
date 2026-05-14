# Kaggle研究会ナレッジ集📚

研究会の中で使われた技術を簡単にまとめたナレッジ集です✨<br>
学習過程で新しいことに挑戦した場合は、是非こちらに書き込んで皆に共有をお願いします🙇‍♀️<br>
***

## EDA（探索的データ分析）・可視化
### データの概要把握
#### head()/ tail()
データフレームのhead()は最初の5行、tail()は最後の5行を表示する。<br>
⇒データに何がどのように含まれているのかを、ざっくりと確認できる。<br>

#### describe()
データフレーム内の数値列の要約統計量（件数、平均、標準偏差、最小値、最大値、四分位数）が一覧表示される。<br>
⇒データの傾向や分布を一瞬で把握できます。<br>

#### info() <br>
データフレーム全体の情報(全体の行数・列数、各列の名前、欠損値、各列のデータ型)を要約して表示<br>
⇒データの型や欠損値の有無を確認できる。<br>

### データの可視化
#### ヒストグラム(histgram)
<img width="376" height="253" alt="image" src="https://github.com/user-attachments/assets/e48bace7-ecb9-4970-9505-b4df5272c854" /><br>
⇒数値データの「分布（ばらつき）」や「傾向」を視覚的に把握できる。<br>

#### 箱ひげ図(boxplot)
データの分布、ばらつき具合、および外れ値を視覚的に把握できる。<br>
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/896911cc-1682-4e9e-ad5d-83cd58fbe2eb" /><br>

#### 相関ヒートマップ(corr+heatmap)
複数特徴量間の相関関係を一度に確認できる。<br>
<img width="500" height="377" alt="image" src="https://github.com/user-attachments/assets/f60101c8-3342-4f64-8270-013bbcbd3c90" /><br>


### EDAライブラリ
#### ydata-profiling（ProfileReport）
データ全体の統計量、各カラムの基本統計量、関係散布図、相関係数、ヒートマップ、欠損値などをレポーティングしてくれる。<br>
https://docs.profiling.ydata.ai/latest/getting-started/concepts/<br>
<img width="800" height="350" alt="image" src="https://github.com/user-attachments/assets/92ba49bc-bf08-43dd-96b6-181bcbd3c8d9" /><br>

#### PyGWalker
notebook上でTableauのような、ノーコードでの可視化、フィルターの追加やデータ型の変更などが行える。<br>
https://docs.kanaries.net/ja/pygwalker<br>
<img width="800" height="350" alt="image" src="https://github.com/user-attachments/assets/5a3499e8-cadf-4430-939c-cd3f090eb82f" />


## 特徴量エンジニアリング(Feature Engineering)
### 特徴量作成
#### 相互作用特徴量(A*B)
2つ以上の特徴量をかけ合わせることで、個々の変数では表現できない変数間の「相乗効果」をモデルに伝え、非線形な関係を捉えることで予測精度を向上させる手法。<br>
<br>
◆メリット：　<br>
・**線形な関係の表現**: 線形モデル（重回帰分析やロジスティック回帰）でも、特徴量同士の組み合わせによる非線形な効果を捉えることが可能になる。<br>
・**隠れた特徴の発見**: 単独では予測に寄与しにくい変数でも、組み合わせることで重要な指標となる場合がある。<br>
<br>
◆デメリット：<br>
・**次元爆発**: 特徴量が多い場合、組み合わせ数が爆発的に増え、計算コストやメモリ消費が増大する。<br>
・**過学習**: 特徴量が増えすぎると、訓練データにだけ適合し、未知のデータへの予測精度が落ちる。<br>
・**解釈の難しさ**: どの組み合わせが効果的か、ドメイン知識なしで見つけるのは困難。<br>
<br>
#### 比率特徴量(A/B)

#### 差分・乖離特徴量（A−平均、|A−基準|）


### 特徴量変換(Feature Transformation)
One-Hot Encoding<br>
Label Encoding<br>
標準化（Standardization）<br>
正規化（Normalization）<br>


### 特徴量選択(Feature Selection)

















