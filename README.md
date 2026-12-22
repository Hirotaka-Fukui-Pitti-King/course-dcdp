# Dynamic Discrete Choice: Econometrics and Computation

**Hirotaka Fukui**

[講義ノート（オンライン版）](https://hirotaka-fukui-pitti-king.github.io/course-dcdp/)

単一主体の動学的離散選択モデル（Discrete Choice Dynamic Programming; DCDP）を対象とした、大学院レベルの計量経済学・数値計算の教材です。観測された状態と選択の系列から、動学的な意思決定を規定する効用関数と状態遷移のパラメータをどのように推定し、推定されたモデルを用いて政策や市場環境の変化を分析するかを学びます。

理論と数値計算を結びつけるため、各推定法の仮定、識別、数式の導出、推定アルゴリズムを説明し、共通の自動車買い替えモデルを用いて R による計算例を示します。数学・確率論・数理統計学・数値解析・計量経済学の基礎から順に学べる構成です。

## 教材の構成

| 分野 | 主な内容 |
| --- | --- |
| 数学の基礎 | 行列とベクトル、連立一次方程式、固有値、数値線形代数（Kronecker 積・Hadamard 積など）、微積分、Taylor 展開、最適化、Markov 連鎖 |
| 確率論・数理統計学 | 確率変数、確率分布、条件付き期待値、標本と推定量、大数の法則、中心極限定理、モーメント推定と統計的推論 |
| 数値解析・計量経済学 | 非線形方程式、数値最適化、疎行列、数値積分、関数近似、Monte Carlo 法、動的計画法、最尤推定、GMM、カーネル推定 |
| 基準モデルと完全求解法 | [自動車買い替えモデル](lesson/01-introduction.qmd)、[NFXP](lesson/02-nfxp.qmd)、[MPEC](lesson/03-mpec.qmd)、有限期間最尤推定、Simulation–Interpolation、Smoothing–Sieve、Index Invertibility |
| 条件付き選択確率（CCP）による推定 | [Hotz–Miller CCP](lesson/04-ccp.qmd)、[Two-Step PML](lesson/05-pml.qmd)、[K-Stage Policy Iteration・NPL](lesson/06-npl.qmd)、Modified NPL、Sequential Fixed-Point Estimation |
| シミュレーション・有限依存性 | [Conditional Choice Simulation](lesson/10-conditional-choice-simulation.qmd)、[Finite Dependence](lesson/11-finite-dependence.qmd) |
| Euler 方程式・モーメントによる推定 | [Euler Equation GMM](lesson/12-euler-equation.qmd)、[Linear IV Regression and ECCP](lesson/13-eccp.qmd)、[Simulated Method of Moments](lesson/14-smm.qmd) |
| 推定法の比較 | [推定法の比較](lesson/09-estimator-comparison.qmd)：共通モデルに基づく推定精度・計算負荷の比較 |

全章の一覧は [目次 (index.qmd)](index.qmd) を参照してください。

## 閲覧方法

- オンライン版では、目次・検索機能から各章を閲覧できます。コード付きの計算例やインタラクティブな図も掲載しています。
- PDF 版は講義サイトのダウンロードメニューから取得できます。
- 本リポジトリには、公開講義ノートの Quarto ソース、参考文献、教材用データおよび保存済みの計算結果を収録しています。

## 参考文献・謝辞

理論と推定法は Rust (1987, 1994)、Hotz and Miller (1993)、Aguirregabiria and Mira (2002) をはじめとする方法論の文献に基づきます。自動車買い替えモデルの数値例は、上武康亮・遠山祐太・若森直樹・渡辺安虎 (2025)『実証ビジネス・エコノミクス』（日本評論社）および同書の [付属コード（第6・7章）](https://github.com/keisemi/empirical_business_economics/tree/cb451dfaf0b8d394b3211e2cbaf37f93161b363e/03_Dynamic_Single_Agent_Ch06_07) を参考にしています。各章の出典は [参考文献一覧](references.bib) を参照してください。

この講義サイトのテンプレートは、柳本和春（Kazuharu Yanagimoto）先生の [Macroeconomics I](https://github.com/kazuyanagimoto/course-kobe-macro1-2026) および [Family Macroeconomics](https://github.com/kazuyanagimoto/course-kobe-macro4-2026) の講義サイト構成を参考に作成したものです。図表の作成は [Empiricist's Workflow：可視化の技術](https://kazuyanagimoto.com/workshop-graduate-2026/lesson/visualization.html) の作法を参考にしています。
