# EaseFence — Tween連続範囲・逆行チェックと設定共通化

[配布ZIPをダウンロード](./EaseFence-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


UIパネルの開閉や視覚アニメーションでは、開始・終了または一部のフレームで位置が正しくても、途中のイージングが許容範囲をはみ出すことがあります。さらにBack OUT_INのように両端の範囲内で一度逆行する場合、範囲だけの検査でも見落とします。

EaseFenceは **指定されたスカラー移動の全区間範囲・方向単調性・時点条件を満たしながら、有限候補から共通イージング設定種類を最小化** するツールです。Linear / Quad / Cubic / Back の多項式モデルで、連続極値を正確な分数で評価します。既存キー時刻や開始/終了位置は変更せず、承認済み設定候補の変更だけを計画します。実アニメーションの副作用、音声、既存Godotプロジェクトの改修は対象外。

## すぐ試す

ZIPを展開し、examples/card.pdf と examples/studio/review.html を開きます。Godot 4.8で examples/studio/godot/project.godot を読み込みF5。SPACEで前後、上下で移動例を選択。実PropertyTweenerの位置サンプルを描画した曲線・許容範囲・指定チェックポイントを確認できます。

Python 3.10以上、標準ライブラリのみで計画。Godot 4.8でネイティブ確認、ReportLabでPDF再生成。

```sh
python3 easefence.py examples/studio.json my_review
godot --headless --path my_review/godot --audio-driver Dummy --rendering-method gl_compatibility -- --report /absolute/new_native.json --save-recipes /absolute/new_approved_recipes.json
```

新規出力先にplan.json、review.html、Godotプロジェクト。CLI終了 0=PASS、3=HOLD、1=不正入力/I/O。ネイティブは実静的Tween.interpolate_valueと実PropertyTweenerの手動custom_stepを使い、計画値・選んだレシピ・許容範囲/単調サンプル/チェックポイントを確認。PASSでのみ承認設定JSONを書き出し、不一致はネイティブHOLD。

## 入力

- title、budget（0–200）、recipes（1–13件）。id（英字始まり英数字/アンダースコア30文字以下）、family（linear/quad/cubic/back）、ease（in/out/in_out/out_in）。linearは同値なのでinだけ。ID・family/ease組は一意。
- motions（1–12件）。id、duration_ticks（1–64、1tick=1/16秒）、start_mpx、end_mpx（-500000–500000の整数、1mpx=1/1000px）、old（既存レシピID）、locked、monotonic（bool）。
- envelope：全区間許容最小/最大（-1000000〜1000000mpx、両端含む）。checkpoints（最大16、厳密昇順tick,lo,hi、両端含む）。choices（1–13候補recipe/cost 0–100、oldを含む、同値費用0）。

開始→終了方向への逆行を許さない場合monotonic=true。開始と終了が同じ場合は一定値として単調。Back OUT_INは最大最小が開始終了の中にあっても途中の逆行に失敗します。最適化は distinct recipe種類→合計費用→変更件数→入力順レシピID列。パラメータ種類の共通化であり、実Tweenオブジェクト共有・処理時間削減・メモリ効果の主張ではありません。

## 多項式と実アプリの関係

正規化時間uに対してLinear u、Quad u²、Cubic u³、BackのINは u²((s+1)u-s)、s=1.70158 を使用。OUTは1-f(1-u)、IN_OUT/OUT_INは半区間に分割。Back IN_OUTではsに1.525倍の係数。導関数根・区間両端を含め連続モデルの極値を正確に評価します。これらの係数・形状は実Godot 4.8で校正しています。他バージョンの内部実装や連続的な浮動小数点出力の完全な同値保証ではありません。ネイティブは極値根・指定時点・サンプルで0.5mpx（0.0005px）許容の実測照合。

## 主例

studio：7移動、既存6種類→3種類、5移動の契約違反→0、費用8/20。Drawer/ReturnはQuadIO、Pulse/Dismissは負方向/正方向の範囲を許したBackIO、Tab/Hint/SoftはLinearを共有。低予算7では4種類残ります。fenceでは端点が合っていてもBackIOの連続極値が範囲外、midでは範囲内のBackOIが方向逆行、constantは一定値のBackも単調性保持。pinnedとholdはHOLD。

## 独立・実アプリ検証

独立Bézier係数・導関数根の厳密計算と全候補直積オラクル537例（234 PASS、303 HOLD）、52,464候補、695制約/費用成立、15不正入力拒否。Godot実校正178移動、11,660サンプル対、静的補間と実PropertyTweenerの全報告値一致、独立多項式最大誤差0.130501mpx。実7例の69移動/レシピ訪問、2,317サンプル、最大差0.01305mpx。古いDrawer設定を差し替えた計画ではネイティブ4問題検出、設定保存を停止。

```sh
bash tests/verify_release.sh /absolute/new_proof_directory
```

公式：[Godot Tween](https://docs.godotengine.org/en/4.8/classes/class_tween.html)、[PropertyTweener](https://docs.godotengine.org/en/4.8/classes/class_propertytweener.html)。SeekLatch（メソッドキー呼出）、KeySpine（線形キー削減）、CycleHarbor（反復端点）とは対象と出力が異なるスカラーイージングの連続極値・逆行設計レビューです。普遍的な新規性・需要は主張しません。

## 制限

単一スカラー値、固定開始終了・期間、列挙した4多項式ファミリー。任意Bezier曲線、Spring/Bounce/Sine等、複数Tween連鎖・ブレンド・遅延/相対移動・ライブフレーム処理・衝突・視覚上のアニメーション品質は保証しません。実Godotバックグラウンドで実Tweenと浮動小数点サンプルを検証。GPU画面や実端末、その他エンジンは未検証。PDFは実サンプルから作成。全合成データ、MIT。
