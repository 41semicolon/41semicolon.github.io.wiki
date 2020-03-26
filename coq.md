# リンク
- [SoftwareFoundations](https://softwarefoundations.cis.upenn.edu/): ボリュームがある入門書
- 公式Doc
    - [標準ライブラリ](https://coq.inria.fr/distrib/current/stdlib/)
    - [タクティック一覧](https://coq.inria.fr/refman/proof-engine/tactics.html)
    - [理論的背景=CIC](https://coq.inria.fr/refman/language/cic.html) 
    - [Coqレポジトリのtheories](https://github.com/coq/coq/tree/master/theories): 証明のお手本として
- articles
    - [Christine Paulin-Mohring『Introduction to the Calculus of Inductive Constructions』](https://hal.inria.fr/hal-01094195/document)
    - [Pierre Castéran, Matthieu Sozeau 『A Gentle Introduction to Type Classes and Relations in Coq』](https://www.labri.fr/perso/casteran/CoqArt/TypeClassesTut/typeclassestut.pdf)
    - [髙橋真『Coqによる定理証明入門』](http://herb.h.kobe-u.ac.jp/coq/coq.pdf)
    - [Yves Bertot『Coq in a Hurry』](https://cel.archives-ouvertes.fr/file/index/docid/459139/filename/coq-hurry.pdf)

# 勉強記録
- [Standard Library](https://coq.inria.fr/library/)を読む
  - [データ型と論理のGist](https://gist.github.com/41semicolon/d525fddc870bba3256d6e8a7d8ea53b9#file-datatype_and_logic-v) 

## typeclass
「2のn乗の計算手続き」と「行列Aのn乗の計算手続き」の実装は極めて似た見た目を持つ。両者は「モノイドのべき乗」としう一般化した概念の例であると理解すべき。**共通する手続き・性質は typeclass上でまとめて構成・証明して、利用する際はそれをinstance化する** というムダのないムーブをしよう:

- モノイドのべき乗の実装
   - べき数が0なら1を返し
   - べき数が S n なら n乗した結果に、もう1回演算した結果を返す（再帰的）

typeclassの実装は単なるパラメータ化されたRecord型とみなせるが、専用の構文 `class`, `instance` が用意されているのでそれを使う。さて、モノイドに交換則を足した可換モノイドでは例えば(xy)^n=x^n y^nが証明できたりする。このようにtypeclassの持つ仕様を少し強めた（＝少し具体化した、少し適用領域を狭めた）typeclass を subclass という。このように typeclass のヒエラルキー構造を作って無駄のない数学的構造やデータ構造を定める習慣を付けよう。
