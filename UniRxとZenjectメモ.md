# UniRx
- https://www.assetstore.unity3d.com/jp/#!/content/17276
- https://github.com/neuecc/UniRx

.NETのReactive Extensions(Rx)ライブラリーをUnityに移植したものです。Webで使われているアプローチをC#で使うことができます。イベントやコルーチンを置き換えるもので、非同期の環境で、何かを実行した後に、これを実行して、その次にこれを実行して、という処理をより柔軟に書くことができます。

コルーチンの欠点として以下が挙げられています。

- コルーチンはIEnumeratorを返す必要があるので、戻り値が使えない
- yield return文はtry-catchで囲めないので、例外が使えない

Rxでは、LINQスタイルのクエリー操作を使った非同期のイベントベースの制御を提供することで、これらを解消しします。

UpdateやOnCollisionEnterなどのゲームループ、KinectやLeap Motionなどのセンサーの入力類は、イベントとして扱えます。Rxでは、これらのイベントをリアクティブ(状況に応じて変化する)なシーケンス(手順)として組み立てたり、時間待ちなどをLINQクエリー操作のスタイルで書けます。

Unityは通常はシングルスレッドとして考えますが、UniRxはjoinやcancel、ゲームオブジェクトへのアクセスなどをマルチスレッドで提供します。

ボタンが押されたり、値が変更されたことがUniRxのイベントで報告されるので、特にuGUIなどのGUIの実装に役立ちます。

# Unity用DI(Dependency Injector)アセット Zenject
- https://github.com/modesttree/Zenject/releases

ひとまず、これ( https://developer.aiming-inc.com/unity/zenject/ )をやると雰囲気掴めそうです。Webではよく使われている技術です。ざっくりいうと、Rigidbodyやら他のスクリプトを使うときに、Awake()やStart()でGetComponentしたり、インスタンスを受け渡したりしていましたが、それらを外部の仕組みが引き受けて自動化してくれるというものです。

(DIツールに、Unityという名前のものがあって紛らわしいけどそっちは関係ないです。目的は同じなので仕組みの解説は参考になります。　https://msdn.microsoft.com/ja-jp/library/hh319722(v=pandp.50).aspx)

