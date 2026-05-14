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


















