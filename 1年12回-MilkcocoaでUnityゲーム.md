# 方針
* 相撲のような押しだすゲーム
* 舞台を作成して、そこから落ちるとアウト
* ゲームに状態はなく、常にゲーム中で参加できる。相手を直接やっつけた回数をスコアとし、負けたら0に戻る(ハイスコアは残しておく)
* 3Dでジャンプあり
* 移動は加速で行う(AddForce)
* 舞台は、ブロックを並べて配置。配置はCSVを利用
 * 通常のブロック
 * 滑るブロック
 * 弾むブロック
 * 死亡ブロック

# プレイヤーの作り方
## Rigidbodyか？CharacterControllerか？
Colliderを利用するには、上記のいずれかが必要。

### CharacterController
* 斜面のある地面の上を移動するキャラクターに最適
* 地面に立っているかがわかる(isGrounded)
* 重力を扱うには自分で処理する必要がある(?)。SimpleMove()は自動的に制御してくれる
* 加速度を使った移動も自分でやる
* 移動はMove()かSimpleMove()

### Rigidbody
* 上記以外のキャラクターで利用
* 重力が使える
* 加速度で制御できる
* 地面に立っているかは自分で判定

### まとめ
地面に立っているようなキャラクターの場合はCharacterControllerの方がよい。地面判定や、斜面を自動的に登ってくれる。

今回は地面に立っているキャラだが、お互いがぶつかったときの処理をRigidbodyに任せたい。

以上から、Rigidbodyでやってみる。以下、課題。
* 地面判定は自力でやる。(OnCollisionEnterで、相手のTagでチェック)
* 加速度での移動をうまくコントロール(AddForceの調整、最高速度の調整)

# プレイヤーを作成する
Unityの新しいProjectを作成して開発をする。
できたプレハブをエクスポートして、milkcocoa-unityに読み込ませてもよい。

## 開発用のプロジェクトを作成
1. Unityを起動
1. [File]>[New Project]で、[Browse...]ボタンを押して、[ドキュメント]>[Unity Projects]フォルダを開く
1. [新しいフォルダー]を押して新しいフォルダーを作成して、[sumouplayer]などに名前を変更して[フォルダーの選択]を押す
1. [File]>[Save Scene]で、「sumou」などでシーンを保存

## 舞台を作成
1. [Hierarchy]ビューの[Create]を押して、[Cube]を作成して、名前を[block]に変更
1. [block]をクリックして、[Inspector]で以下を設定
 1. [Tag]>[Add Tags...]を押して、[Tags]のElement0に「Ground」を入力
 1. [block]をクリックして、[Tag]>[Ground]を選択
 1. [Transform]>[Scale]のXとZを10にする
 1. [Game]>[Free Aspect]を[16:9]に変更
 1. [Main Camera]を選択して、[Position][Y]を「5.5」、[Z]を「-7」。[Rotation]の[X]を45に設定
1. [Hierarcy]ビューの[Create]>[Directional Light]を追加

## プレイヤーの作成
1. [Hierarchy]ビューの[Create]>[Cube]を選択して、名前を「Player」に変更
1. [Player]の[Tag]を[Player]に変更
1. [Project]ビューの[Create]>[Material]を選択して、名前を「matPlayer」に変更。適当な色を設定して、Playerにドラッグ＆ドロップ
1. [Player]を選択して、[Inspector]の[Transform][Position][Y]を1にする
1. [Player]を選択して、[Inspector]の[Add Component]>[Physics]>[Rigidbody]を追加

以上で、入れ物の作成は完了。モデルを適用する場合は、モデルデータをPlayerオブジェクトの子供にして、Playerオブジェクトの[Mesh Renderer]を無効にすれば、動作はそのままで表示するモデルを変更することができる。

## 操作スクリプトとPhysicMaterial
移動は、矢印キーの方向にx-z軸で直接動く。

1. [Project]ビュー>[Create]>[C# Script]で新しいスクリプトを作成して、「CPlayer」に名前を変更
1. 作成した[CPlayer]を、[Player]オブジェクトにドラッグ＆ドロップして割り当てる
1. 作成したCPlayer.csをダブルクリックして、エディタで開く

````cs
using UnityEngine;
using System.Collections;

public class CPlayer : MonoBehaviour {

	// Use this for initialization
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {
		// 移動方向を確認
		Vector3 move = Vector3.zero;
		move.x = Input.GetAxisRaw("Horizontal");
		move.z = Input.GetAxisRaw("Vertical");

		// 移動キーが押されたかの判定(magnitudeはベクトルの長さ)
		if (move.magnitude > 0.5f) {
			// 向きを設定
			transform.rotation = Quaternion.LookRotation(move);

			// 加速
			rigidbody.AddForce(move*10.0f);
		}
	}
}
````

# Unityちゃんを試しに実装してみる
1. [Unity chan! 公式サイトのガイドライン](http://unity-chan.com/contents/guideline/)に接続して、ライセンスを確認後、ページ下の「ユニティちゃんライセンス」にチェックして「データをダウンロードする」を押す
1. 3Dの通常か、SDのユニティちゃんをダウンロード
1. ダウンロードしたunitypackageファイルを、Unityの[Project]ビューにドラッグ＆ドロップして、すべてインポートする
1. [Project]ビューの[UnityChan]>[Prefabs]>[Directional light for UnityChan]を、[Hierarchy]ビューにドラッグ＆ドロップ
1. [Project]ビューの[UnityChan]>[SD_unity chan]>[Prefabs]>[SD_unitychan_generic]を、[Hierarchy]ビューにドラッグ＆ドロップ
1. [Hierarchy]ビューにドロップしたユニティちゃんをPlayerの子供にする
1. [Player]オブジェクトの[Mesh Renderer]を無効にする
1. ユニティちゃんのX,Z座標を0、Y座標を-0.5にする
1. [Directional light]があると、ユニティちゃんの影が見えなくなるので、[Directional Light]は削除
1. 影をきれいにするには、[Directional light for UnityChan]を選択して、[Inspector]の[Light]の[Resolution]を[High Resolution]などに変更する

# ユニティちゃんのアニメを制御する
現在は組み込みのアクションと表情になっているので、自前で制御することを目指す。

## 各スクリプトの役割
### Idle Changer
矢印キーに応じて、アニメを切り替える

### Spring Manager
髪の毛などに物理挙動を与える

### Random Wind
* ランダムに風を吹かせる
* 風を吹かせるチェックの描画

### Auto Blinkfor SD
* 自動まばたき

### Face Update
* 表情の制御。
* 表情のインターフェースの描画。

## モーションデータ
* SD_unitychan_motion_Genric で制御
* アニメーションデータ本体は、[Project]>[UnityChan]>[SD_unitychan]>[Animations]>[SD_unitychan_motion_Generic]のモデル内
* アニメーションの切り替えのAnimatorは、上記のパスのAnimatorアイコン
* 最初のアニメは、Animator.Play(アニメ名)で切り替え
* それ以外の切り替えは、なるべくAnimatorにフラグを設定

## アニメーターを自作
1. [Project]>[Create]>[Animator Controller]で、新しいアニメーターを作成して、任意の名前をつける
1. 作成したアニメーターをダブルクリックして、[Animator]ビューで表示
1. [Animator]ビューで[Layers]の[+]を押してLayerを追加したら、Nameを「face」にする
1. [SD_unitychan_motion_Generic]アニメーターを開いて、[Standing(loop)][Walking(loop)][Running(loop)]をコピーして、新しく作成したアニメーターに貼り付ける
1. [Parameters]の[+]を押して、[Float]を選び、「vel」という名前にする
1. [Parameters]の[+]を押して、[Trigger]を選び、「jump」という名前にする
1. [Standing(loop)]で右クリック>[Make Transition]を選んで、[Walking(loop)]に接続
1. 作成したTransitionをクリックして選んで、[Conditions]を[vel]に変更して、[Greater]、パラメータは仮に「1」にして様子を見る
1. [Walking(loop)]を右クリック>[Make Transition]を選んで、[Standing(loop)]に接続
1. [Walking]>[Standing]のTransitionを選択して、[Conditions]を[vel]に変更して、[Less]、パラメータは仮に「1」にして様子を見る

以上ができたら、ひとまず様子を見る。

1. [Project]に作成した新しいアニメーターを、ユニティちゃんの[Animator]>[Controller]にドラッグ＆ドロップ
1. [Idle Changer(Script)]の左のチェックを外して無効にする
1. [Project]>[Create]>[C# Script]で新しいスクリプトを作成して、「SumouAnim」などの名前にする
1. [SumouAnim]を[Hierarchy]ビューの[SD_unitychan_generic]オブジェクトにドラッグ＆ドロップ
1. [SumouAnim]をダブルクリックしてエディタで開く
1. 「IdleChanger」(元)を参考にして作成
1. 元の12行目の[RequireComponent・・・]の行をコピーして、同じような場所に貼り付ける
1. 元の19行目の[private Animator anim;]をコピーして、同じような場所に貼り付ける
1. 元の33行目の[anim = Get・・・]の行を、同じような場所に貼り付ける

````cs
using UnityEngine;
using System.Collections;

// Require these components when using this script
[RequireComponent(typeof(Animator))]

public class SumouAnim : MonoBehaviour {
	private Animator anim;						// Animatorへの参照

	// Use this for initialization
	void Start () {
		anim = GetComponent<Animator> ();
	}
	
	// Update is called once per frame
	void Update () {
		anim.SetFloat("vel",transform.parent.rigidbody.velocity.magnitude);
	}
}
````

* 同様にして、走るアニメもMake Transitionでつなげてみよう。パラメータは、Walkが0.1、Runが1程度がよさそう

# Faceのエラーは次回



















