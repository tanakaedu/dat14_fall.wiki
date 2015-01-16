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
>|cs|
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
||<










