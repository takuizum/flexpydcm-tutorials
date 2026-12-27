# flexpydcm-tutorials

[English](README.md) | 日本語

診断分類モデル（DCM。認知診断モデル、CDM とも呼ぶ）の Python ライブラリ
[flexpydcm](https://github.com/takuizum/flexpydcm) のチュートリアルのノートブック。どれも 1 種類の分析について、
手順と結果を 1 つずつ説明する。手元に何もインストールせずに Google Colab で動く（最初のコードセルが flexpydcm を
インストールする）。GitHub 上では、実行しなくても結果が表示される。

## チュートリアル

分析の目的ごとに分けてある。チュートリアル 0〜2 は 1 つのテストを、回答から報告する習得プロファイルまでたどる。
ただし、どのノートブックも単独で動く。

| チュートリアル | 内容 | データ | 開く |
|---|---|---|---|
| [0. クイックスタート](notebooks/00_quickstart.ja.ipynb) | 回答データと Q 行列の読み込み、G-DINA モデルの推定、項目パラメータと正答確率、属性の分布、受検者ごとの習得確率 | ECPE の文法セクション: 2922 人、28 項目、3 属性（Templin & Hoffman, 2013。flexpydcm に同梱） | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/00_quickstart.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/00_quickstart.ipynb) |
| [1. 項目モデルの選択](notebooks/01_item_models.ja.ipynb) | DINA・DINO・A-CDM・LLM・RRUM・G-DINA、AIC / BIC と尤度比検定、項目ごとの縮約モデルの Wald 検定と尤度比検定（Wald 検定が働かない場合を含む）、項目ごとに違うモデル、$M_2$・RMSEA2・SRMSR、項目と項目対の適合度 | ECPE（チュートリアル 0 と同じ） | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/01_item_models.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/01_item_models.ipynb) |
| [2. 受検者の分類](notebooks/02_classification.ja.ipynb) | 属性パターンの事後分布、EAP・MAP・MLE、習得プロファイル、分類の正確さと一貫性（パターン別、項目数別）、新しい受検者と欠測、受検者適合度（$l_z$、appropriateness の検定） | ECPE（チュートリアル 0 と同じ） | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/02_classification.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/02_classification.ipynb) |
| [3. 属性の分布](notebooks/03_structural_models.ja.ipynb) | 飽和モデルと、8 属性では識別されない理由、独立・対数線形・高次モデルの比較、構造モデルの選択で習得率・項目パラメータ・分類がどう変わるか、属性の階層とパラメータの数え方 | 分数の引き算: 536 人、20 項目、8 属性（Tatsuoka, 1990。同梱）、ECPE | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/03_structural_models.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/03_structural_models.ipynb) |
| [4. Q 行列の点検](notebooks/04_q_matrix_validation.ja.ipynb) | 識別性の条件、PVAF・stepwise Wald 法・Hull 法による経験的な検証とその一致の程度、提案された Q 行列での再推定、誤りの場所が分かっているシミュレーション、モデルを使わない精緻化 | ECPE、分数の引き算、生成データ | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/04_q_matrix_validation.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/04_q_matrix_validation.ipynb) |
| [5. 回答から Q 行列を推定する](notebooks/05_q_matrix_estimation.ja.ipynb) | 属性の数（平行分析、モデル比較）、因子負荷量・変分ベイズ（DINA）・罰則付き尤度による Q 行列の推定、参照の Q 行列との対応づけ、実データでの推定結果の読み方 | 生成データ（DINA、3 属性、20 項目、2000 人）、ECPE | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/05_q_matrix_estimation.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/05_q_matrix_estimation.ipynb) |
| [6. 群の比較と DIF](notebooks/06_multigroup_dif.ja.ipynb) | 多母集団モデル（群ごとの属性の分布）、習得率の群間比較、Wald 検定と尤度比検定による DIF の検出、群別の項目パラメータ、比較がアンカー項目に依存すること、群を考慮した採点 | TIMSS 2011 の小学 4 年生の算数（オーストリア）: 1010 人、47 項目、男女（R の CDM パッケージの `data.timss11.G4.AUT.part`） | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/06_multigroup_dif.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/06_multigroup_dif.ipynb) |
| [7. 変分ベイズ](notebooks/07_variational_bayes.ja.ipynb) | 変分ベイズが推定するもの（共役事前分布、平均場近似、ELBO）、事後平均と事後標準偏差、最尤推定との比較、小標本と境界の推定値、事前分布への感度、ELBO によるモデル比較、採点 | ECPE とその部分標本 | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/07_variational_bayes.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/07_variational_bayes.ipynb) |
| [8. モデルを使わない分類（小さい標本）](notebooks/08_nonparametric.ja.ipynb) | NPC と GNPC: 理想反応、ハミング距離と重み付きハミング距離、同順位とシード、小標本での EM との比較（実データと生成データ）、ノンパラメトリックな方法がうまく働かない場合 | ECPE、分数の引き算、生成データ（DINA、A-CDM） | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/08_nonparametric.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/08_nonparametric.ipynb) |
| [9. 縦断データ](notebooks/09_longitudinal.ja.ipynb) | 隠れマルコフ DCM: 時点間の習得と忘却、独立・均一・忘却なしの遷移の比較、別々の分類から変化を数えてはいけない理由、測定不変性と漏れた項目、一部の時点の欠席 | 生成データ（15 項目、3 属性、3 時点、1000 人） | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/09_longitudinal.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/09_longitudinal.ipynb) |
| [10. 多肢選択式の項目](notebooks/10_multiple_choice.ja.ipynb) | 選択肢ごとの Q 行列と MC-DINA モデル、選んだ選択肢が正誤に付け加える情報、選択肢の符号づけの誤りの見つけ方、変分ベイズと MC-NPC による小標本の分析、誤答に符号がない場合 | 生成データ（4 つの選択肢を持つ 12 項目、3 属性） | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/10_multiple_choice.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/10_multiple_choice.ipynb) |
| [11. 標準誤差、検定、信頼区間](notebooks/11_inference.ja.ipynb) | 複数の推定結果の比較、パラメータについての仮説の Wald 検定、ラグランジュ乗数検定、プロファイル尤度による信頼区間、小さい標本とブートストラップ | ECPE とその部分標本 | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/11_inference.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/11_inference.ipynb) |
| [12. DIF のある項目が複数ある場合のスクリーニング](notebooks/12_dif_screening.ja.ipynb) | 多くの項目の DIF が群の比較に与える影響、アンカーを選ぶ 3 つの方法、効果量、マンテル・ヘンツェル法と純化 | 生成データ（18 項目、3 属性、1000 人ずつの 2 群） | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/12_dif_screening.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/12_dif_screening.ipynb) |
| [13. 報告のための図と表](notebooks/13_plots_and_tables.ja.ipynb) | `flexpydcm.plotting`: 項目、属性、受検者、適合度、Q 行列、精度、時点間の変化の図と、その読み方 | ECPE、生成データ | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/13_plots_and_tables.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/13_plots_and_tables.ipynb) |
| [14. ギブスサンプラーによるベイズ推定](notebooks/14_bayesian_gibbs.ja.ipynb) | G-DINA モデルの事後分布からの標本抽出、収束の確認、小標本での EM・変分ベイズとの比較、主張が成り立つ確率 | ECPE の 500 人 | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/14_bayesian_gibbs.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/14_bayesian_gibbs.ipynb) |

## ケーススタディ

1 つのデータを最初から最後まで分析する。手法の説明は短くし、どう判断するかに重点を置く。手法の詳細はチュートリアルに
ある。

| ケーススタディ | 内容 | データ | 開く |
|---|---|---|---|
| [文法テストを Q 行列の点検から報告まで分析する](notebooks/ecpe.ja.ipynb) | Q 行列の点検、項目モデルと属性の階層を合わせた選択、絶対的な適合度と項目対、分類の正確さと報告できること、集団と 1 人の受検者への報告、結果が判断にどのくらい依存するか | ECPE（チュートリアル 0 と同じ） | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/ecpe.ja.ipynb) [English](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/ecpe.ipynb) |

## 補足

- ノートブックは PyPI の最新の flexpydcm をインストールし、そのリリースにある機能だけを使う。
- ECPE と分数の引き算のデータは flexpydcm に同梱されている（`flexpydcm.datasets`）ので、ほとんどのノートブックは
  何もダウンロードしない。チュートリアル 6 は、TIMSS のデータを R の CDM パッケージの CRAN のミラーから
  ダウンロードし、[rdata](https://pypi.org/project/rdata/) で読む（最初のセルがインストールする）。このデータは
  flexpydcm にもこのリポジトリにも同梱していない。
- 生成データを使うノートブックは、そのことを本文に書き、シードを固定している。flexpydcm には縦断データと、
  選択肢に符号の付いた多肢選択式のデータが同梱されていないので、チュートリアル 9 と 10 は生成データだけを使う。
- ノートブックは分析が示すことをそのまま書く。このデータで手法がうまく働かない場合も含む。
- ノートブックは、Colab の CPU でそれぞれ 1〜2 分で終わる。その一部は、初めて推定するときにモデルをコンパイルする
  時間である。
- flexpydcm のすべての機能と、それぞれを R とどう照合したかは
  [flexpydcm の README](https://github.com/takuizum/flexpydcm/blob/main/README.ja.md) にある。文献は各ノートブックの
  末尾にある。

## ノートブックを変えるとき

ノートブックは `X.ipynb` と `X.ja.ipynb` の組で、コードは同じ（コメントを除く）。出力ごとコミットするので、変えたら
両言語とも実行し直して検査する:

```bash
uv run jupyter nbconvert --to notebook --execute --inplace notebooks/X.ipynb notebooks/X.ja.ipynb
uv run ruff check . && uv run ruff format --check .
uv run pytest -m "not slow"          # 組、Colab のリンク、保存された出力
uv run pytest -m slow -k "runs and X" # 1 つのノートブックのコードを実行する
```

`uv` は Colab と同じく PyPI の最新の flexpydcm を入れる（`uv.lock` はコミットしない）。開発中の flexpydcm で試すとき:

```bash
uv run --with "flexpydcm @ git+https://github.com/takuizum/flexpydcm@develop" pytest -m slow -k X
```

まだリリースされていない機能を使うノートブックは、flexpydcm のリリースまでブランチに置いておく。

### Colab の実機で確かめる

Colab に入っている Python、pandas、numpy、JAX は手元の環境と違うので、手元で動くノートブックが Colab で動かないことが
ある。ノートブックのコードを変えたときと flexpydcm のリリースの前には、
[Colab CLI](https://pypi.org/project/google-colab-cli/) で Colab そのものの上で実行する:

```bash
uv tool install google-colab-cli
colab sessions                         # 初回は Google アカウントでサインインする
scripts/run_on_colab.sh X              # 1 本だけ。引数なしなら全部
```

スクリプトは CPU の VM を借り、ノートブックごとに新しいカーネルで実行して、最後に VM を返す。まだ PyPI にない flexpydcm で
確かめるときは `FLEXPYDCM` を指定する（スクリプトの冒頭を参照）。

## ライセンス

MIT。データの権利はそれぞれの作者にある（各ノートブックの文献を参照）。
