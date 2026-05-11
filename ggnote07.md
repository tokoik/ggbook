## ゲームグラフィックス特論

第 7 回   物理ベースの陰影付け

## 物理的に正確な照明計算

放射照度  (Irradiance)  と放射輝度  (Radiance)

2

## 平行光源  (directional lights)

![](ggnote/image2.emf "図 7")

3

無限の彼方にある光源

## 放射束  (radiant flux)

4

輸送

到達

![](ggnote/image3.emf "図 8")

エネルギー量は同じ

発生

## 放射照度  (irradiance)

![](ggnote/image4.emf "図 1")

5

## 面の放射照度は入射光の放射照度で決定される

6

Lambert  の余弦法則

## 任意の方向から入射する光の放射照度

![](ggnote/image8.png "図 2")

光はあらゆる方向から到来する

7

放射照度は

到来した光の

合計になる

## 放射発散度  (radiant exitance)

8

![](ggnote/image9.emf "図 4")

## 放射輝度  (radiance)

![](ggnote/image10.emf "図 5")

9

立体角

単位面積

レンダリングは放射輝度を実際の画像系と同様に計測（計算）すること

![](ggnote/image31.png "図 10")

## 円周角と立体角

円周角  (radian)

立体角  (steradian)

![](ggnote/image32.png "コンテンツ プレースホルダー 14")

10

![](ggnote/image35.png "コンテンツ プレースホルダー 12")

## 陰影付けの基礎

拡散反射・鏡面反射と Blinn-Phong モデル

## 陰影付けとは

12

## 拡散反射光の放射輝度

![](ggnote/image37.emf "図 6")

13

## 拡散反射光による陰影

![](ggnote/image39.png "コンテンツ プレースホルダー 4")

14

## 鏡面反射光の放射輝度

15

## 輝き係数

16

cosine lobe  の正規化

確率密度なら総和は 1

![](ggnote/image40.emf "コンテンツ プレースホルダー 6")

## 鏡面反射成分による陰影

![](ggnote/image50.png "コンテンツ プレースホルダー 2")

17

## 放射輝度

18

## 陰影付け方程式の実装

19

![latex-image-1.pdf](ggnote/image51.emf "図 4")

![latex-image-1.pdf](ggnote/image52.emf "図 5")

![latex-image-1.pdf](ggnote/image53.emf "図 6")

互いに依存している

## 輝き係数によるハイライトの制御

正規化しない場合

20

![](ggnote/image60.png "図 1")

![](ggnote/image66.png "図 2")

![](ggnote/image70.png "図 3")

小

大

m

m  = 10

m  = 50

m  = 90

![rshi10.tiff](ggnote/image71.tiff "図 14")

![rshi50.tiff](ggnote/image72.tiff "図 17")

![rshi90.tiff](ggnote/image73.tiff "図 18")

K shi  = 10

K shi  = 50

K shi  = 90

## BRDF

双方向反射率分布関数

21

## BRDF

22

![latex-image-1.pdf](ggnote/image74.emf "図 2")

![latex-image-1.pdf](ggnote/image75.emf "図 4")

## 光源が点の場合の  BRDF

光源が面積を持たない

複数光源による放射輝度

23

![latex-image-1.pdf](ggnote/image76.emf "図 2")

![latex-image-1.pdf](ggnote/image77.emf "図 3")

## BRDF  の性質

24

## BRDF  と二色性反射モデル

![](ggnote/image78.png "コンテンツ プレースホルダー 8")

25

## 指向性半球反射率

26

色

\[Graphic: other: http://schemas.openxmlformats.org/presentationml/2006/ole\]

## 指向性半球反射率と  BRDF  の関係

\[Graphic: other: http://schemas.openxmlformats.org/presentationml/2006/ole\]

27

## Phong  のモデルの  BRDF

28

これが   Phong   の陰影付モデルに （暗黙的に）採用されていた  BRDF

## Phong  のモデルの  BRDF  の特性

29

## 鏡面反射項の指向性半球反射率

30

## 中間ベクトルを用いた場合

31

## Blinn-Phong  と  Hoffman–Sloan

Blinn-Phong \[1977\]

Blinn, James F. "Models of light reflection for computer synthesized pictures."  Proceedings of the 4th annual conference on Computer graphics and interactive techniques . 1977.

Hoffman–Sloan \[2008\]

Akenine -Moller, Tomas, Eric Haines, and Naty Hoffman.  Real-time rendering . AK Peters/ crc  Press, 2019.

※  この講義のネタ本の前の版（以前はこれを使っていた）

32

![](ggnote/image81.jpeg "図 5")

## フレネル反射

表面反射と本体反射の配分

33

## 表面反射と本体反射

表面反射  (Surface reflection)

物体の内部に進入せずに表面で発生する反射

鏡面反射

本体反射  (Body reflection)

物体内部に進入した光が散乱して外部に再放出されることにより発生する反射

拡散反射

反射の仕方による分類  →  反射する場所による分類

34

## フレネル反射  (Fresnel Reflectance)

![](ggnote/image82.emf "図 10")

35

R i

L

T

- N

N

q i

q i

q t

n 1

n 2

L

L t

L i

スネルの法則

正反射方向

![latex-image-1.pdf](ggnote/image84.emf "図 6")

![latex-image-1.pdf](ggnote/image85.emf "図 8")

## フレネルの式

![latex-image-1.pdf](ggnote/image87.emf "コンテンツ プレースホルダー 14")

\[Graphic: other: http://schemas.openxmlformats.org/drawingml/2006/chart\]

36

屈折率の比   n

入射角

反射率   R F ( q i )

n :  屈折率の比

## Schlick  の近似

![latex-image-1.pdf](ggnote/image88.emf "コンテンツ プレースホルダー 14")

\[Graphic: other: http://schemas.openxmlformats.org/drawingml/2006/chart\]

37

屈折率の比   n  = 1.5

入射角

## 内部反射  (Internal Reflection)

光が透明な物体の内部から外部に出る時

38

R i

L

T

-n

N

q i

q i

q t

n 1

n 2

光ファイバが 光を漏らさない 理由

![latex-image-1.pdf](ggnote/image89.emf "図 3")

![latex-image-1.pdf](ggnote/image90.emf "図 5")

## 内部反射と外部反射の反射率

内部反射

\[Graphic: other: http://schemas.openxmlformats.org/drawingml/2006/chart\]

外部反射

\[Graphic: other: http://schemas.openxmlformats.org/drawingml/2006/chart\]

39

屈折率の比   n

入射角

屈折率

の比   n

入射角

## 拡散  BRDF  項はフレネル反射率に依存する

40

r ： アルベド  (albedo,  反射能 ) ，入射光のうち鏡面反射に回らなかった光に対する反射率（実行拡散反射率、ベースカラー）

拡散反射色はフレネルの法則とアルベドで決まる

Shirley  の式

k norm   はエネルギー保存を保証することにより決まる定数

![latex-image-1.pdf](ggnote/image91.emf "図 3")

拡散反射色は入射光から鏡面反射色を引いたものにアルベドをかけたもの

![latex-image-1.pdf](ggnote/image92.emf "図 6")

![latex-image-1.pdf](ggnote/image93.emf "図 7")

Ashikhmin   と  Shirley  の式

## BTDF

\[Graphic: other: http://schemas.openxmlformats.org/presentationml/2006/ole\]

41

## BSDF

Bidirectional Scattering Distribution Function

双方向散乱分布関数

BRDF

物体外部から物体表面に当たる光の反射率

BTDF

物体内部から物体表面に当たる光の透過率

BSDF

BRDF  と  BTDF  を合わせたもの

![](ggnote/image98.png "コンテンツ プレースホルダー 7")

42

## 微小面モデル

表面の粗さを確率分布で表す

43

## 微小形状  (Micro geometry)

面の粗さが小さいとき

![](ggnote/image99.emf "コンテンツ プレースホルダー 19")

面の粗さが大きいとき

![](ggnote/image100.emf "コンテンツ プレースホルダー 16")

44

反射光の散らばりが少ない

反射光の散らばりが大きい

## 微小形状による効果

![](ggnote/image101.emf "図 4")

45

シャドウィング

マスキング

相互反射

微小形状によって入射光の影が発生する

微小形状によって反射光がさえぎられる

微小形状の内部で相互反射が発生する

## 入射角と微小形状の高さ

![](ggnote/image102.emf "コンテンツ プレースホルダー 17")

![](ggnote/image103.emf "コンテンツ プレースホルダー 12")

光の入射角が深いとき

光の入射角が浅いとき

46

反射光の散らばりが大きい （鏡面反射が弱い）

反射光の散らばりは小さい （鏡面反射が強い）

粗い深い部分まで光が届く

滑らかな浅い部分にしか光が届かない

## 再帰性反射  (Retro-reflection)

光の入射方向が視線と一致するときに最も明るくなる現象

滑らかな表面では入射光の正反射方向が最も明るくなる

47

![](ggnote/image104.emf "図 7")

![](ggnote/image105.emf "図 8")

## 微小面理論  (Microfacet Theory)

Torrance and Sparrow \[1967\]

Torrance, Kenneth E., and Ephraim M. Sparrow. "Theory for off-specular reflection from roughened surfaces."  JOSA  57.9 (1967): 1105-1114.

Blinn \[1977\]

Blinn, James F. "Models of light reflection for computer synthesized pictures."  ACM SIGGRAPH Computer Graphics . Vol. 11. No. 2. ACM, 1977.

Cook and Torrance \[1981\]

Cook, Robert L., and Kenneth E. Torrance. "A reflectance model for computer graphics."  ACM  Siggraph  Computer Graphics . Vol. 15. No. 3. ACM, 1981.

48

## 微小面モデル

![](ggnote/image106.emf "コンテンツ プレースホルダー 5")

49

N

## 表面の粗さの微小面によるモデル化

![](ggnote/image109.png "図 4")

50

## 微小面の法線が特定方向に向く確率

\[Graphic: other: http://schemas.openxmlformats.org/presentationml/2006/ole\]

51

\[Graphic: other: http://schemas.openxmlformats.org/presentationml/2006/ole\]

## 法線分布関数   (normal distribution function, NDF)  

52

Beckmann 分布

正規分布

余弦の べき乗

Trowbridge-Reitz  分布

GGX

## Beckmann  分布を用いた微小面モデル

Torrance-Sparrow \[1967\]

Torrance, Kenneth E., and Ephraim M. Sparrow. "Theory for off-specular reflection from roughened surfaces."  Journal of the Optical society of America  57.9 (1967): 1105-1114.

Cook-Torrance \[1982\]

Cook, Robert  L., and Kenneth E. Torrance. "A reflectance model for computer graphics."  ACM Transactions on Graphics ( ToG )  1.1 (1982): 7-24.

53

![](ggnote/image112.jpeg "図 5")

実は会ったことがある

![](ggnote/image113.jpeg "図 8")

## GGX モデル (Trowbridge-Reitz 分布)

Trowbridge-Reitz  分布  \[1975\]  を採用

Trowbridge, T. S., and Karl P. Reitz. "Average irregularity representation of a rough surface for ray reflection."  Journal of the optical society of America  65.5 (1975): 531-536.

Walter らが提案し Unreal Engine・Unity 等の主要エンジンで採用

Walter, Bruce, et al. "Microfacet models for refraction through rough surfaces."  Rendering techniques  2007 (2007): 18th.

現在のリアルタイムゲームエンジンにおける事実上の 標準  NDF

54

## GGX  モデルは  “heavy tail” （裾が重い）

リニアスケール

ログスケール

55

![プロットの出力](ggnote/image114.png "Picture 2")

![プロットの出力](ggnote/image115.png "Picture 4")

GGX  は土台の面が大きく傾いても反射光が出る

Beckmann  は基準面の傾きが大きいと反射光が出ない

## GGX  と  Beckmann  系の見え方の違い

ハイライトの広がり

Beckmann  系はハイライトが比較的コンパクトだが  GGX  は長く伸びるハイライト（ glossy tail ） 

グレージング角での振る舞い

Beckmann  系は反射が急激に弱くなるが  GGX  は反射が残る 

実測  BRDF  と一致しやすい

実際の表面には稀に大きな傾きを持つ微小面が存在する

( 特に研磨されていない金属や塗装面では )  微細な傷や凹凸が完全なガウス分布には従わない

それらを  Beckmann  は指数関数的に切り捨てるが  GGX  は寄与が残る

ハイライトが「現実っぽく粘る」・粗さを上げたときの変化が自然

56

実物の金属やプラスチックではこっちの方が現実に近い

グレージング角  (Grazing Angle):  光や電波が物質表面に対して 極めて浅い角度（ほぼ水平、 90 度に近い入射角） で入射する角度

## 幾何減衰係数  (GAF)

表面の粗さによる遮蔽の影響

57

## 幾何減衰係数  (Geometric Attenuation Factor, GAF)

58

![](ggnote/image116.emf "図 6")

マスキング

シャドウイング

凹凸を三角形でモデル化した場合

## Slide 59

![](ggnote/image117.emf "コンテンツ プレースホルダー 13")

59

## 微小面理論にもとづく  BRDF

60

## Torrance and Sparrow  の  BRDF

幾何減衰係数

可視度項  (Visibility Term ，後述 )

61

![latex-image-1.pdf](ggnote/image118.emf "図 3")

![latex-image-1.pdf](ggnote/image119.emf "図 4")

## Smith  の幾何減衰係数

表面の粗さに依存した２つの幾何減衰係数

Sancer   よって導かれ  Stam  が  diffraction BRDF  で用いたもの

Sancer, Maurice. "Shadow-corrected electromagnetic scattering from a randomly rough surface."  IEEE Transactions on Antennas and Propagation  17.5 (1969): 577-585.

Smith  によって導かれ  HTSG BRDF  モデルで用いられたもの

Smith, Bruce. "Geometrical shadowing of a random rough surface."  IEEE transactions on antennas and propagation  15.5 (1967): 668-671.

両方とも、とても複雑で計算コストが高い

Schlick  によって導かれた  Smith  の幾何減衰係数の近似

62

![latex-image-1.pdf](ggnote/image120.emf "図 4")

![latex-image-1.pdf](ggnote/image120.emf "図 7")

## どの幾何減衰係数を選ぶべきか

法線分布関数  NDF  も幾何減衰係数  GAF  も表面の凹凸で決まる

したがって  NDF  と  GAF  は依存している

しかし  NDF  が同じでも凹凸の形が異なれば  GAF  が異なる

Smith  の幾何減数係数と  Torrance-Sparrow  は数学的に妥当である

さらに  Smith  の幾何減衰係数の方がランダムな微小面の振舞いによく一致する

Heitz, Eric. "Understanding the masking-shadowing function in microfacet-based BRDFs."  Journal of Computer Graphics Techniques  3.2 (2014): 32-91.

63

## Smith の高さ相関マスキング・シャドウイング

64

## Phong BRDF  の微小面  BRDF

65

法線分布関数に  cos  のべき乗を用いた  BRDF

## 可視度項  (visibility term)

66

可視度項

## 微小面  BRDF  における幾何減衰係数

67

## さまざまな可視度項  (visibility term)

68

## 正反射 ベクトルか中間ベクトルか

正反射ベクトル

![正反射ベクトル.eps](ggnote/image121.emf "コンテンツ プレースホルダー 5")

中間ベクトル

![中間ベクトル.eps](ggnote/image122.emf "コンテンツ プレースホルダー 6")

69

L   と  V   の中間ベクトル  H   と 法線ベクトル  N   がなす角  q h

L   の反射ベクトル  R   と 視線ベクトル  V   がなす角  a r

## レンダリング結果の違い

![](ggnote/image123.png "phong")

![](ggnote/image126.png "rough")

正反射ベクトルによるハイライト

中間ベクトルによるハイライト

70

篠原 靖知 :“ 粗い物体の表面形状計測に基づく陰影付けモデルの決定および樹脂成型物の質感設計への応用 ,”  和歌山大学システム工学部卒業論文  (2001)

## 現実のシーン

71

![P1000685.JPG](ggnote/image127.jpeg "図 1")

![P1000717.JPG](ggnote/image128.jpeg "図 2")

![P1000831.JPG](ggnote/image129.jpeg "図 3")

![P1000832.JPG](ggnote/image130.jpeg "図 4")

## マルチスキャッタリング微小面モデル

従来の単一散乱 Cook-Torrance BRDF は高ラフネスでエネルギーを失う

微小面間の多重反射（マルチスキャッタリング）を無視していることが原因

LTC (Linearly Transformed Cosines) \[2016\]

Heitz, Eric, et al. "Real-time polygonal-light shading with linearly transformed cosines."  ACM Transactions on Graphics (TOG)  35.4 (2016): 1-8.

多重反射 Smith 微小面 BSDF を提案

Multiple scattering compensation (Kulla–Conty) \[2017\]

Kulla, Christopher, and Alejandro Conty. "Revisiting physically based shading at  imageworks ."  SIGGRAPH Course, Physically Based Shading  2.3 (2017). 

リアルタイム向けのエネルギー補償近似を提案

事前計算テーブルで補償項を求め、失われたエネルギーを回復

72

UE5 に統合済み

## VNDF  (Visible Normal Distribution Function)

可視法線分布関数

従来の NDF ベースサンプリングでは遮蔽される法線も含まれ非効率

Heitz VNDF sampling \[2014\]

Heitz, Eric, and Eugene  d'Eon . "Importance sampling microfacet‐based BSDFs using the distribution of visible normals."  Computer Graphics Forum . Vol. 33. No. 4. 2014.

NDF 全体ではなく可視法線の分布からサンプリング

可視法線のみをサンプリングすることで分散を大幅に削減

レイトレーシング時代のスペキュラ重点サンプリングの標準手法

リアルタイムレイトレーシング（DXR, Vulkan RT）で実用的に使用

73

## リアルタイムレイトレーシングと  BRDF  評価

DXR / Vulkan Ray Tracing  でハードウェアレイトレーシングが実用化

ラスタライズ時代の「光源ループで直接評価」から、レイベースの反射計算へ

ReSTIR  \[2020\]

Bitterli , Benedikt, et al. "Spatiotemporal reservoir resampling for real-time ray tracing with dynamic direct lighting."  ACM Transactions on Graphics (TOG)  39.4 (2020): 148-1. 

時空間リザーバーによる多光源の効率的サンプリング

RTXDI (Real-Time  eXtreme  Direct Illumination)

NVIDIA  による多数の動的ライト（数百 〜 数万）をリアルタイムに扱うための直接照明アルゴリズム／ SDK

BRDF  の重点サンプリング（ VNDF  サンプリング等）が不可欠

AAA  タイトルで標準的に採用（ 2020 年代〜）

74

## 拡散反射と異方性の反射モデル

Oren-Nayar・Kajiya-Kay・Marschner

## Oren-Nayer BRDF

拡散 反射面  (Lambertian facets)  に微小面理論を適用

Oren, Michael, and Shree K. Nayar. "Generalization of Lambert's reflectance model." Proceedings of the 21st annual conference on Computer graphics and interactive techniques. 1994.

76

粗さ  s  は面全体の法線ベクトルと微小面の法線ベクトルのなす角の標準偏差

![latex-image-1.pdf](ggnote/image131.emf "図 2")

## 粗さ  s

s = 0.0

![on0.png](ggnote/image139.png "コンテンツ プレースホルダー 9")

s = 3.0

![on5.png](ggnote/image140.png "コンテンツ プレースホルダー 10")

77

## 実装

78

L proj

V proj

![latex-image-1.pdf](ggnote/image141.emf "図 7")

![latex-image-1.pdf](ggnote/image142.emf "図 8")

![latex-image-1.pdf](ggnote/image143.emf "図 15")

![latex-image-1.pdf](ggnote/image144.emf "図 16")

## Disney Diffuse (Burley Diffuse)

Burley Diffuse \[2012\]

Burley, Brent, and Walt Disney Animation Studios. "Physically-based shading at  disney ."  Acm   siggraph . Vol. 2012. No. 2012. vol. 2012, 2012.

Lambert 拡散反射を実測に合うように改良したモデル

フレネルベースの再帰性反射 (retroreflection) 項を含む

粗い表面でのグレージング角における明るさを物理的に表現

Oren-Nayar より計算コストが低く、リアルタイム向け

Oren-Nayar は微小面モデルにもとづいて物理的に導出した

Burley Diffuse は実測  BRDF  にフィットする軽量近似

現在の主要ゲームエンジンのデフォルト拡散反射モデル

79

## Lambert  モデルに角度に依存した補正を行う

80

## 異方性をもつ面

面の粗さが方向によって異なる

81

![](ggnote/image145.png "図 1")

![](ggnote/image146.png "図 2")

（自宅の鍋）

（嫁さまの頭）

反射光の広がりが方向によって異なる

## 円柱に対する鏡面反射

![円柱の反射.eps](ggnote/image147.emf "コンテンツ プレースホルダー 4")

82

## 異方性  BRDF

The Kajiya-Kay BRDF (The Banks BRDF)

83

![Kajiya-Kay.eps](ggnote/image148.emf "図 6")

鏡面反射光

拡散反射光

![latex-image-1.pdf](ggnote/image149.emf "図 5")

![latex-image-1.pdf](ggnote/image150.emf "図 7")

これを輝き係数でベキ乗する

## 髪の毛の陰影付けモデル

Marschner \[2003\]

Marschner, Stephen R., et al. "Light scattering from human hair fibers."  ACM Transactions on Graphics (TOG) . Vol. 22. No. 3. ACM, 2003.

Chiang \[2015\]

Chiang, Matt Jen-Yuan, et al. "A practical and controllable hair and fur model for production path tracing."  ACM SIGGRAPH 2015 Talks . 2015. 1-1.

d’Eon  \[2011\]

d'Eon , Eugene, et al. "An energy‐conserving hair reflectance model."  Computer Graphics Forum . Vol. 30. No. 4. Oxford, UK: Blackwell Publishing Ltd, 2011.

84

## Marschner  のモデル

85

![](ggnote/image151.emf "図 10")

![](ggnote/image152.emf "図 12")

- 髪のハイライトが 2 本見える（一次・二次ハイライト）
- 色が内部散乱で変わる（特にブロンドや赤毛）
- 計算コストが高い
- パラメータ調整が難しい

## Marschner  のモデルの改良

d'Eon   のモデル

Marschner ：単一散乱のみで髪 1 本の見え方を重視

d’Eon ：多重散乱（ dual scattering ）を導入し束全体を表現

d’Eon は明るさ・柔らかさ（特に明るい髪）を大幅改善

ボリューム的な光の拡散を近似的に追加

より現実的だが計算コストとモデルの複雑さは増加

Chiang  のモデル

Marschner ：物理ベースの単一散乱モデルで高精度だが複雑

Chiang ：同じ R/TT/TRT 構造を維持しつつ実用向けに簡略化

Chiang はエネルギー保存と数値安定性を改善

パラメータが直感的（ color ・ roughness ・ melanin など）

制作現場・リアルタイム用途に適した効率的モデル

86

## Physically-Based Shading at Disney

物理的整合性と直感的操作性を両立した統一モデル

87

![The image showcases a diagram detailing the development of a new BRDF model used in the animation of Wreck-It Ralph and other Disney productions, emphasizing the balance of artistic control and technical robustness.  AI 生成コンテンツは誤りを含む可能性があります。](ggnote/image168.png "コンテンツ プレースホルダー 8")

## CG  ソフトウェアを主に活用するのはアーティスト

物理的整合性と直感的操作性を両立した統一モデル

従来のシェーディングモデルは物理的に不正確だったりアーティストが扱いにくかったり 

材質ごとに異なるモデルが必要 

マイクロファセットモデル（ Cook–Torrance ）を基盤 

実測データに基づく設計 

パラメータを 知覚ベース に再定義 

現在の映画・ゲーム業界のデファクト標準 

Unreal Engine / Unity / Blender  などに採用 

88

![The image displays a material properties panel for a Principled BSDF shader, with various sliders and options set for base color, roughness, metallic, IOR, thickness, and other parameters.  AI 生成コンテンツは誤りを含む可能性があります。](ggnote/image169.png "コンテンツ プレースホルダー 12")

Blender  の  Principled BSDF  シェーダノード

## Disney “Principled” B R DF

Principled BRDF \[2012\]

Burley, Brent, and Walt Disney Animation Studios. "Physically-based shading at  disney ."  ACM SIGGRAPH . Vol. 2012. No. 2012. vol. 2012, 2012.

albedo   ( 反射能  /  ベースカラー ), metallic ( 金属度 ), roughness ( 粗さ )  の 3 つのパラメータで材質を記述する メタリック - ラフネスワークフロー

拡散反射に Burley Diffuse、鏡面反射に GGX NDF + Smith G AF  + Schlick F resnel  を採用している

ゲーム業界の標準マテリアルモデル

89

## Disney “Principled” B S DF

Principled BSDF \[2015\]

Burley, Brent. "Extending the Disney BRDF to a BSDF with integrated subsurface scattering."  SIGGRAPH Course: Physically Based Shading in Theory and Practice. ACM,  19.7 (2015): 9.

Principled BRDF \[2012\]  が表面反射のみだったのを透過・内部散乱も扱うように改良（より「実物質」に近い）

Unreal Engine, Unity, glTF 2.0 仕様の基盤

アーティストが直感的にパラメータを調整でき、物理的妥当性も保証する

90

## Disney “Principled” BSDF  のパラメータ

| ■ 基本パラメータ | baseColor | 表面の基本色（アルベド） |
|----|----|----|
|  | metallic | 金属かどうか（ 0:  非金属  / 1:  金属） |
|  | roughness | 表面の粗さ（ハイライトの広がり） |
| ■ スペキュラ関連 | specular | 非金属の Fresnel 強度（屈折率に対応） |
|  | specularTint | スペキュラに色味を付与 |
|  | anisotropic | 異方性（ヘアラインなど） |
| ■ 拡張ローブ | clearcoat | 追加の薄い鏡面層 |
|  | clearcoatGloss | その粗さ |
|  | sheen | 布のような柔らかい反射 |
|  | sheenTint | sheen  の色味 |
| ■ 透過・サブサーフェス | subsurface | 表面下散乱（皮膚・蝋など） |
|  | transmission | 透過（ガラスなど）  |

91

## BRDF の計測と表現

実測データの取得・因子分解・テーブル化

## 実測にもとづく  BRDF / BTF

計測方法

ゴニオメーター  (Goniometer)

imaging bidirectional  reflectmeter

イメージベースド手法

データベース

MERL BRDF Database (Mitsubishi Electric Research Laboratories)

https://www.merl.com/research/downloads/BRDF

CUReD  Database (Columbia-Utrecht Reflectance and Texture Database)

https://www.cs.columbia.edu/CAVE/software/curet/

University of Bonn BTF Database (Bonn Database)

https://cg.cs.uni-bonn.de/research/btfdbb-btf-database-bonn-and-measurement-lab

93

## 計測  BRDF  の表現

BRDF  の測定結果

巨大で密に標本化された４次元データ

SVBRDF  では６次元

ノイズを含んでいる

そのままではレンダリングに使えない

計測値と一致する解析的な  BRDF  モデルを選択しパラメータを算出する

非常にコンパクトな表現になる

レンダリングも速い

BRDF  モデルの選択は単純だとは限らない

複数の  BRDF  の項の重み付け和で表現する

Lafortune BRDF

94

## BRDF のテーブル化

BRDF は４変数の関数

多数の仰角と方位角に対するデータを配列に格納し，必要な BRDF 値を補間により求める

実験的に取得された BRDF 値にも応用できる

実験データに含まれる雑音やデータの欠落の取り扱いに注意が必要である

等方性の表面において BRDF は３変数で表せる

３次元テクスチャマップが応用できる

それでも非常にメモリを食う

BRDF データのコンパクト化

以下のことを回避できる

精密な理論モデルの評価（計算）コスト

記憶容量の要求

取得したデータの雑音の影響

95

## 因子分解による方法

BRDF は４変数の関数

入射角の仰角と方位角

反射角の仰角と方位角

因子分解による近似

４変数関数を二つの２変数関数の積の和で近似する

96

![latex-image-1.pdf](ggnote/image170.emf "図 3")

## テクスチャの応用

97

q ( w o )

p ( w i )

![](ggnote/image172.png "図 9")

## 表面下散乱

SSS・BSSRDF と半透明マテリアル

## 表面下散乱

表面下散乱が少ない

![](ggnote/image173.png "コンテンツ プレースホルダー 8")

表面下散乱が多い

![](ggnote/image174.png "コンテンツ プレースホルダー 7")

99

https://github.com/tokoik/imsss

\[Graphic: other: http://schemas.openxmlformats.org/presentationml/2006/ole\]

\[Graphic: other: http://schemas.openxmlformats.org/presentationml/2006/ole\]

## 表面下散乱を考慮する場合

BRDF  は表面下散乱を考慮していない

鏡面反射光も拡散反射光も入射点から放射されると考える（ 局所表面下散乱 ）

表面下散乱がある場合

鏡面反射光は入射点で反射するが拡散反射光の放射位置は入射点と異なる

入射位置から放射位置に輸送される光が存在する

100

![](ggnote/image177.emf "コンテンツ プレースホルダー 6")

## 表面下散乱がある場合の反射光

![](ggnote/image189.png "Renderin2001_256kb")

101

## Screen Space Sub-Surface Scattering

102

https://github.com/tokoik/imsss

![](ggnote/image200.png "スクリーン空間表面下散乱1")

## 表面下散乱の発展  (2015  以降 )

Separable SSS \[2015\]

Jimenez, Jorge, et al. "Separable subsurface scattering." Computer Graphics Forum. Vol. 34. No. 6. 2015.

分離可能カーネルによる近似

Screen-Space SSS  にはシルエット崩れや遮蔽部での破綻があった

Disney SSS \[2015\]

Burley \[2015\]  は正規化拡散プロファイルを提案

ReSTIR  SSS \[2024\]

Werner, Mirco, Vincent Schüßler, and Carsten  Dachsbacher . " ReSTIR  subsurface scattering for real-time path tracing."  Proceedings of the ACM on Computer Graphics and Interactive Techniques  7.3 (2024): 1-19.

リアルタイムパストレーシング環境での正確な表面下散乱

103

## マテリアル研究の最前線

SVBRDF・ニューラル BRDF・PBR の今後

## BSSRDF

105

## さらに一般化

材質は物体表面全体で均一ではない

単一の物質でも粗さや汚れなどで変化する

SVBRDF (Spatially Varying BRDF)  または  SBRDF (Spatial BRDF)

Goldman, Dan B., et al. "Shape and spatially-varying  brdfs  from photometric stereo."  IEEE Transactions on Pattern Analysis and Machine Intelligence  32.6 (2010): 1060-1071.

光の偏光

偏光面によって反射率や透過率が異なる

光の輸送

two BRDF

two BTDF (Bidirectional Transmission Distribution Function)

106

## SVBRDF （空間変動  BRDF ）キャプチャ

物体表面の位置によって  BRDF  パラメータが変化するモデル

マルチフラッシュ撮影による平面サンプルからのキャプチャが主流

キャリブレーション済みマルチライト撮影

Quixel  /  Megascans ,  PolyHaven   等

ゴニオメーター精密だが低速

実用的にはカメラベースの手法が主流

PBR  テクスチャの作成

albedo, normal, roughness, metallic  マップとして出力

従来の等方性  BRDF 100  材質（ MERL  データベース）から空間変動対応へ進化

107

## ニューラル  BRDF  フィッティング

深層学習を用いて多視点写真から  BRDF  パラメータを推定

NeRF   ベースのマテリアル分解

形状・照明・ BRDF  を同時推定

Neural BRDF

ニューラルネットワークで  BRDF  関数そのものを近似

解析的モデル（ GGX  等）のパラメータフィッティングにも応用

少数の入力画像から高品質な  PBR  マテリアルを生成可能

研究段階からプロダクション応用へ移行中

108

## 物理ベースレンダリングの現状と今後

標準ワークフロー

メタリック・ラフネス +  GGX + Smith GAF + Schlick Fresnel

エネルギー補償  (Kulla-Conty)  によるマルチスキャッタリング対応

リアルタイム  RT  の普及により  BRDF  サンプリング手法が重要に

ニューラルマテリアル

SVBRDF  による実世界材質の忠実な再現

今後の課題: 異方性マテリアル、布地・毛髪の統一モデル、波動光学効果

109

## 物理ベースの陰影付け

110

## 宿題

111

## 宿題プログラムの生成画像

Blinn-Phong  モデルの陰影

![](ggnote/image204.png "コンテンツ プレースホルダー 16")

Kajiya -Kay  モデルの陰影

![](ggnote/image208.png "コンテンツ プレースホルダー 11")

112

## 試験

日時と場所

6 月 9 日（火）　第 2 時限

B101

持ち込み参照物

以下を除く

パソコン

スマートフォン等ネットワーク接続可能な端末類

自分以外の人間

配点

試験 60 点

宿題 40 点

113

## このセクションの概要

平行光源と光線ベクトル — 光の方向の定義

放射束・放射照度 — 面に届くエネルギーの計算

放射発散度 — 面の色（反射率）との関係

放射輝度 — レンダリングで最終的に求める量

円周角と立体角 — 放射輝度を厳密に定義する道具

## このセクションの概要

陰影付けの定義 — 視線方向の放射輝度を求める問題

鏡面反射光と Blinn-Phong モデル

陰影付け方程式の実装 — 拡散＋鏡面の統合

輝き係数と cosine lobe の正規化

## このセクションの概要

BRDF の定義 — 入射光と反射光の比率を記述する関数

物理的性質: 相反性・非負性・エネルギー保存

二色性反射モデルと Disney Principled BRDF

指向性半球反射率によるエネルギー保存の検証

Phong BRDF の正規化と微小面モデルへの橋渡し

## このセクションの概要

表面反射と本体反射 — 光の入射時に起こる2つの経路

フレネルの式と Schlick 近似 — 反射率の角度依存性

内部反射・全反射 — 屈折率の比が決める臨界角

拡散 BRDF とフレネル反射率の関係

BTDF・BSDF — 透過光を含む散乱の一般的な枠組み

## このセクションの概要

微小形状の効果 — シャドウイング・マスキング・相互反射

法線分布関数 (NDF) — Beckmann から GGX へ

幾何減衰係数 (GAF) — Smith モデルと高さ相関

Cook-Torrance BRDF の構成と可視度項による最適化

## このセクションの概要

Oren-Nayar BRDF — 粗い拡散反射面の微小面モデル

異方性をもつ面 — 方向で異なる粗さの表現

Kajiya-Kay BRDF — 円柱状微小構造の鏡面反射

Marschner モデル — R・TT・TRT の3光路による毛髪の陰影付け

## このセクションの概要

実測にもとづく BRDF — ゴニオメーターとイメージベース計測

計測 BRDF の表現方法 — テーブル化と 3D テクスチャ

因子分解による近似 — 4変数関数の2変数分解

テクスチャへの応用 — リアルタイム実装の実現

## このセクションの概要

表面下散乱とは — BRDF の「入射点＝反射点」の仮定を超える

拡散プロファイルと半透明マテリアルの近似

Screen-Space SSS — スクリーン空間での効率的な処理

BSSRDF — 入射点と放射点が異なる散乱関数の定義

## このセクションの概要

SVBRDF — 空間的に変化する材質パラメータのキャプチャ

ニューラル BRDF — 深層学習によるマテリアル推定

物理ベースレンダリングの現状 — 標準ワークフローの確立

今後の課題 — 異方性マテリアル・布地・毛髪の統一モデル

## PBR 実装パイプラインの全体像

入力テクスチャ: albedo, metallic, roughness, normal の4枚

シェーダ処理: 各光源に対して中間ベクトル H を計算し BRDF を評価

Cook-Torrance BRDF: f = (D · F · G) / (4 · cosθi · cosθo)

出力: 拡散反射 (1−metallic)·fd + 鏡面反射 fs の和 = 放射輝度

UE5/Unity 標準: メタリック・ラフネスワークフロー

## PBR パラメータの効果と調整指針

metallic = 0（誘電体）: F0 ≈ 0.04, 拡散反射あり

metallic = 1（金属）: F0 = albedo色, 拡散反射なし

roughness: 0.0（鏡面）→ 1.0（完全拡散）, α = roughness²

代表的な F0: 水 0.02, ガラス 0.04, ダイヤモンド 0.17, 鉄 0.56

金 (1.0, 0.71, 0.29), 銅 (0.95, 0.64, 0.54)

## PBR 実装の落とし穴と対策

① ゼロ除算: max(NdotL, 1e-5), max(NdotV, 1e-5) で保護

② エネルギー保存違反: 拡散項に (1−F) を乗算, Kulla-Conty 補償

③ roughness remapping 忘れ: α = roughness² を使う

④ HDR 出力にトーンマッピング未適用: ACES / Reinhard 必須

⑤ 法線の正規化漏れ: 補間後の法線は normalize() が必要

## BRDF の検証手法

ホワイトファーネステスト: 均一環境光 + 白球 → 完全白を期待

指向性半球反射率 ρ(cosθi) ≤ 1 のプロット確認

参照レンダラ（Mitsuba / pbrt）との一致検証

Disney BRDF Explorer で視覚的にパラメータ応答を確認

## Cook-Torrance BRDF の GLSL 実装

// GGX (Trowbridge-Reitz) NDF

float D_GGX(float NdotH, float a) {

    float a2 = a \* a;

    float d = NdotH \* NdotH \* (a2 - 1.0) + 1.0;

    return a2 / (PI \* d \* d);

}

// Schlick Fresnel

vec3 F_Schlick(float VdotH, vec3 F0) {

    return F0 + (1.0 - F0) \* pow(1.0 - VdotH, 5.0);

}

// Smith GGX height-correlated visibility

float V_SmithGGX(float NdotL, float NdotV, float a) {

    float a2 = a \* a;

    float vL = NdotV \* sqrt(NdotL\*NdotL\*(1.0-a2) + a2);

    float vV = NdotL \* sqrt(NdotV\*NdotV\*(1.0-a2) + a2);

    return 0.5 / max(vL + vV, 1e-5);

}

## 完全な PBR フラグメントシェーダの構造

1. テクスチャから albedo, metallic, roughness, normal を取得

2. F0 = mix(vec3(0.04), albedo, metallic)

3. 各光源: H = normalize(L+V), NdotH/NdotL/NdotV/VdotH を算出

4. specular = D_GGX × F_Schlick × V_SmithGGX

5. diffuse = (1−metallic) × (1−F) × albedo/π

6. Lo += (diffuse + specular) × lightColor × NdotL

7. トーンマッピング + ガンマ補正 → 最終出力
