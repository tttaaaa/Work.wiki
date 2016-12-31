# 社会で数学を使うには

自分は数学の研究をしたいが，
基礎研究は趣味の世界でいいかなと考えている．それは基礎研究における自分の能力や愛情の
かけ方のたりなさを知っているし，今そこで戦うよりは研究者として生きる道を模索したいと考えているから．

社会に出た経験のある数学者として，社会で出てくる分野に数学的な定式化，
及び，応用を含めた数学自体の分野間の融合を目指したい．

そのための調査をここに残す．

作業がぐちゃぐちゃになることが多いので，やる作業を分割した．(社会人になって得たスキル)

## 社会＋数学を調べてるページ等
  - [CREST 現代の数理科学と連携するモデリング手法の構築](https://www.jst.go.jp/kisoken/crest/research_area/ongoing/bunyah26-1.html)
  - [リーディング大学院](http://fmsp.ms.u-tokyo.ac.jp/)
  - [数学・数理科学と諸科学・産業との連携による数学イノベーションの推進(文部科学省)](http://www.mext.go.jp/a_menu/math/)
  - [情報論的学習理論と機械学習 (IBISML) 研究会](http://ibisml.org/)
  - [革新知能統合研究センター 数理科学チーム](http://www.riken.jp/research/labs/aip/generic_tech/math_sci/)
  - [富士通ソーシャル数理共同研究部門](https://www.imi.kyushu-u.ac.jp/academic_staffs/department/38)

## 社会＋数学で読んだ論文，読みたい論文

現在は『ロボットは東大に入れるか』で数学の問題を担当されていた，[穴井 宏和先生](http://researchmap.jp/anai/)の論文を読書中．
計算アルゴリズムを理解して，どこまでできるのか調べたい．
- Race against the Teens -- Benchmarking Mechanized Math on Pre-university Problems
- Simplifying Urban Network Security Games with Cut-Based Graph Contraction
- Agent-based Analysis for Design of Signage Systems in Large-scale Facilities
- Efficient subformula orders for real quantifier elimination of non-prenex formulas
- Scaling-Up Urban Network Security Games with Graph Contraction


## 社会＋数学を考える

## 数学＋機械学習の論文
現在はここに記載する．



[はてなブログ](http://mathetake.hatenablog.com/entry/2016/12/20/005632)から引用させてもらいました．
内容についての説明などを加えて独自にしていきます．
## 1.フィッシャー情報計量の特異点とパラメータの一意性に関する論文

[A Regularity Condition of the Information Matrix of a Multilayer Perceptron Network]
無料ではない．読みたい…．

[Recovering a Feed-Forward Net From Its Output](https://www.researchgate.net/publication/10832623_A_Regularity_Condition_of_the_Information_Matrix_of_a_Multilayer_Perceptron_Network)

[Reconstructing a neural net from its output.](https://papers.nips.cc/paper/748-recovering-a-feed-forward-net-from-its-output.pdf)

[Functionally equivalent feedforward neural networks]
ローカルに保存した．
出力関数が同じになるような２つのネットワークは、ニューロンの入れ替えなどの階層構造からくる自由度から来ている事を３層ネットワークに関して示した。


[Identifying Linear Combinations of Ridge Functions](http://www2.math.technion.ac.il/~pinkus/papers/mart.pdf)
直接ニューラルネットとは関係ないが、各レイヤーから次のレイヤーの素子への関数の一般系であるRidge関数と言うクラスに関する論文。

[On the Geometry of Feedforward Neural Network Error Surfaces]
みつからない．
とある同値関係で同値になるニューラルネットワークの組は、特定の自然なパラメータの置換により同値になると言う論文。とあるWeyl群が自然にパラメータの空間に作用してることが分かります。

[The Metric Structure of Weight Space]
入手できず．


[Uniqueness of the weights for minimal feedforward nets with a given input-output map](http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=FB81B6A67D7A8D9BC379F66381DBCFF5?doi=10.1.1.29.6931&rep=rep1&type=pdf)

Feffermanの論文と少し違うが、その先駆けとなった論文。
3層ネットワークの場合、出力関数から自明な同型を除いて一意的にパラメータを決定できる、と言うもの。



## 2. 評価関数のプラトーや極小値問題/学習力学に関する論文

[Deep Neural Networksの力学的解析](http://sacral.c.u-tokyo.ac.jp/pdf/mototake_jsai_2015.pdf)

ニューロンの発火の時間発展だと考えて、学習の力学を数値的に解析した論文。




## 3.畳み込みニューラルネットワークに関する論文

(2-3-1)[1512.06293] A Mathematical Theory of Deep Convolutional Neural Networks for Feature Extraction
畳み込みネットワークが、ある特定のパターンを持った入力に対して優れた認識性能をはっきすること証明/解析した論文。

(2-3-2)[1603.07285] A guide to convolution arithmetic for deep learning
これはちょっと番外的ですが、CNNのinput shape, kernel shape, zero padding, strides and output shapeに関する代数的な計算をひたすらしたものです。


## 4.普遍性定理/近似理論に関する論文


[Learning Functions: When Is Deep Better Than Shallow](https://arxiv.org/pdf/1603.00988.pdf)

[Deep vs. shallow networks : An approximation theory perspective](https://arxiv.org/pdf/1608.03287.pdf)
厳密な近似理論を使って、特定のクラスの関数をモデリングするのに”深い”方が”浅い”ものより優れていることを証明した。

[Error bounds for approximations with deep ReLU networks](https://arxiv.org/pdf/1610.01145.pdf)
近似理論

[Neural Network with Unbounded Activation Functions is Universal Approximator](https://arxiv.org/pdf/1505.03654v2.pdf)
非有界な活性化関数を使ったネットワークの普遍性定理についての論文。

## 5.幾何的論文

(On the Complexity of Neural Network Classifiers: A Comparison Between Shallow and Deep Architectures)[http://deeplearning.cs.cmu.edu/pdfs/Bianchini.Scarselli.pdf]

(確率分布をモデリングする場合において)、「ネットワークの表現力の豊かさ」＝「出力関数の値が0以上になる点の集合の幾何学的複雑さ」＝「その集合のBetti数の大きさ」と考えてその上限と下限が層の深さ、素子の数に対してどのくらいのオーダーなのか評価した論文。

[Exponential expressivity in deep neural networks through transient chaos](https://papers.nips.cc/paper/6322-exponential-expressivity-in-deep-neural-networks-through-transient-chaos.pdf)
リーマン幾何の観点から、ディープなネットワークの表現力を解析した論文。


## 5.群論的論文

[Group Equivariant Convolutional Networks](https://arxiv.org/pdf/1602.07576v3.pdf)
CNNの特徴量の平行移動普遍性を一般化して考え、より複雑な対称性(回転対称性やReflection)を考慮したネットワークGroup Equivariant Convolutional Networksを提案。

## その他
[Why does Deep Learning work?](https://arxiv.org/pdf/1412.6621v3.pdf) - A perspective from Group Theory
群作用の観点から、制限付きボルツマシンの学習を使った事前学習(貪欲学習)の有効さを説明した論文。結構数学的にきっちりしてる印象。





### [Why does deep and cheap learning work so well?](https://arxiv.org/pdf/1608.08225v2.pdf)
著名なMITとHarvardの物理学者が物理学的視点から明快に、DNNが何故上手くいくのか説明している。
