Unityのアニメシステムmecanimについて掘り下げる。

資料はUnityの[公式サイトの開発者ドキュメント MecanimAnimationSystem](http://docs-jp.unity3d.com/Documentation/Manual/MecanimAnimationSystem.html)

# GenericとHumanoid
- Genericは非人型などに適用するアニメシステム。Humanoidは人型。これまでGenericでやっていたが、本来はHumanoidの方が適切だったかも。
- Androidなど向けには、Genericの方がよさそう > [こちら](http://docs-jp.unity3d.com/Documentation/Manual/MecanimPeformanceandOptimization.html)

# AnimatorControllerの状態の作成
右クリック>Create State>Emptyとしなくても、アニメをドラッグ＆ドロップすればよい。

# ApplyRootMotionは外す
移動をアニメによって制御する場合はこのチェックを入れる。通常は外しておく。
http://docs.unity3d.com/ScriptReference/Animator-applyRootMotion.html

# StateMachine
[ドキュメント](http://docs-jp.unity3d.com/Documentation/Manual/StateMachineBasics.html)

- 最初のアニメは、オレンジの状態。右クリック>Set As Defaultで変更できる
- Any Stateは、常に発動できる状態。Any Stateを遷移先にすることはできない
- Atomicにチェックを入れると、途中で遷移の変更が行われない
- soloにチェックを入れると、その遷移中は他の遷移にうつらないようにする
- muteにチェックを入れたトランザクションは無視される

# アニメの細かい制御
http://docs-jp.unity3d.com/Documentation/Manual/TargetMatching.html

# 修正
- Animatorウィンドウのfaceレイヤーを選択して、表情データをドラッグ＆ドロップして用意する
 - Idle以外のスクリプトは有効にしておいてよい
- 地面から離れた時に、ongroundトリガーをリセットする
- Idle<>Walk<>Runの間の条件にongroundを追加して、地面中じゃないと移行しないようにする。
- PhysicMaterialを作成して、Bouncenessを0。CombineをMinimumにする
- 移動時に、加速する値が斜めを考慮していないので、調整する
- RigidbodyのDragを調整して、最高速を調整できる

(以上で動作がまだおかしいとき)
- 立ち、歩き、走りからJumpToTopへのAtomic以外は全て外す
- JumpToTopからTopToGroundへのトランジションを作成

# 加速の仕方をプログラムで制御
RididbodyのDragで速度調整をしたが、それだとジャンプの挙動にも影響がでる。また、着地時とジャンプ中で操作性を変えることもできないので、速度の制御はプログラムで行うこととする。

## 方針
- 移動はRigidbodyのvelocityを利用
- x-z方向の減速に、空気抵抗と同じような処理を入れる。publicで変数を作成して調整できるようにする。
- ジャンプ中の加速と空気抵抗には、移動中と別のパラメータを設定できるようにする。

