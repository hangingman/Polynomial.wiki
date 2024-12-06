# クラス説明

## 概要

* このパッケージは、GNU General Public License (GPL) の下で自由に配布されています。詳細は [http://www.gnu.org/copyleft/gpl.html](http://www.gnu.org/copyleft/gpl.html) を参照してください。
* **多項式に関連するクラス**:
    * [**Polynomial**](./Polynomial): 1変数の多項式
    * [**PolynomialM**](./PolynomialM): 多変数の多項式
    * [**RationalPoly**](./RationalPoly): 1変数の有理多項式
    * [**RationalPolyM**](./RationalPolyM): 多変数の有理多項式
* **係数**:
    * デフォルトでは、係数は **Integer** または **Float** です。また、**Z/pZ (p:素数)** にも対応しています。
    * `require "rational"` または `require "complex"` を利用することで、**Rational**（有理数）や **Complex**（複素数）を使用することができます。
    * その他の体や環についても、定義すれば使用可能です。
* **グレブナー基底**:
    * 多変数の多項式では、以下の係数型をサポートしています:
        * **Integer**, **Z/pZ (p:素数)**, **Rational**, **Float**, **Complex**
    * 1変数の多項式では、以下の係数型をサポートしています:
        * **Integer** 係数の多項式
        * **Integer** 係数のローラン多項式
* **因数分解**:
    * 1変数多項式に対して、**Integer** および **Rational** 係数での因数分解をサポートします。
* **超実数（非標準解析）クラス**:
    * [**HyperReal**](./HyperReal) クラスは非標準解析をサポートします。
    * 無限大、無限小、極限、微分、オート微分に対応しています。
* **数学関数の拡張**:
    * **MathExt** モジュールは、以下のクラス向けの多くの関数をサポートしています:
        * **HyperReal**, **Rational**, **Polynomial**, **RationalPoly** など
* **数論**:
    * **Number** モジュールは数論や代数に関連するいくつかの関数を含んでいます。
* **サンプルスクリプト**:
    * サンプルスクリプトは `sample-*.rb` を参照してください。