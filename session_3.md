**[TOC]**
- **rendering phase**
- **ここで、frameとはどういうもの？**
- **`addPostFrameCallBack` vs `endOfFrame.then`**
- **iosアプリのライフサイクルイベントの確認方法**
- **エラー**


---


## **rendering phase**
[参照](https://medium.com/@ahmeddhus/addpostframecallback-vs-endofframe-then-in-widgetsbinding-with-rendering-a8ed5d527669)

> 1. Layout phase: During the layout phase, the dimensions and positions of the widgets are calculated. it ensures that the widgets are properly positioned and sized on the screen.
> 2. Painting phase: During the painting phase, the widgets are painted on the screen using the dimensions and positions calculated during the layout phase. The painting phase involves traversing the widgets tree and calling the paint method of each widget.
> 3. Compositing phase: The compositing phase takes the painted widgets and combines them into a single image that can be displayed on the screen.
> 4. Rasterizing phase: in this final phase, the engine receives the updated layer tree containing the drawing instructions and converts them into pixels. in other words, the scene is displayed on the screen as a matrix of pixels.

## session_3の課題に以下の要件があります。
> 新しい画面が表示されたら、0.5 秒後に前回まで作っていた画面に遷移する
> - ヒントとして、[WidgetsBinding.instance.endOfFrame](https://api.flutter.dev/flutter/scheduler/SchedulerBinding/endOfFrame.html) を利用すると、画面のレイアウトの計算が終わって描画されはじめたタイミングで処理を実行することができます。

## **ここで、frameとはどういうもの？以下、claudeより**

フレームとは時間の単位
フレームは「画面が更新される瞬間」を意味します。モバイルデバイスでは通常、1秒間に60回（60 FPS）または120回（120 FPS）画面が更新されます。つまり、何もしなくても1秒間に60〜120のフレームが常に生成され続けています。
緑色のContainerだけを表示する単純なアプリであっても：
dartコピーclass MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: Container(color: Colors.green),
      ),
    );
  }
}
このアプリを実行すると：

最初のフレーム（フレーム1）で緑色のContainerが描画されます
その後もアプリが実行され続ける限り、フレーム2、3、4...と続いていきます
ただし、UIに変更がなければ、これらの後続フレームでは再描画は発生しません

アイドル状態のフレーム
UIに変更がない場合でも、Flutterのレンダリングエンジンは依然としてフレームを生成し続けます。これらは「アイドル状態のフレーム」と考えることができます。変更がないため実際の再描画は行われませんが、フレームのタイミング自体は存在します。
これは映画のフレームに例えると理解しやすいかもしれません。静止画のシーンであっても、映画のフレームは進み続けています。同様に、UIが静的であっても、フレームのカウントは進み続けます。
ウィジェットの更新とフレーム
もし何らかの理由で緑色のContainerを青色に変更したい場合：
dartコピー// 何らかのイベントで色を変更
setState(() {
  _containerColor = Colors.blue;
});
このsetState()が呼ばれると：

次のフレーム（例えばフレーム50）でウィジェットが再構築される
青色のContainerが描画される
その後も変更がなければアイドル状態のフレームが続く

まとめ
シンプルな緑色のContainerだけのアプリでも：

フレーム1で最初の描画が行われる
その後もフレーム2、3、4...と時間の経過とともに続く
UIに変更がなければ、これらの後続フレームでは実際の再描画は最適化されるが、フレームとしては存在する

フレームはアプリの実行中常に存在し続け、それはウィジェットの複雑さや状態の変化とは独立しています。フレームは時間の流れを表す概念であり、画面の更新サイクルそのものを指します。

---
## **`addPostFrameCallBack` vs `endOfFrame.then`**
[参照](https://medium.com/@ahmeddhus/addpostframecallback-vs-endofframe-then-in-widgetsbinding-with-rendering-a8ed5d527669)

以下、Claudeより

両者のタイミングは基本的に同じですが、実装方法の違いから細かい挙動の違いがあります。addPostFrameCallbackはより単純で直接的なコールバック登録であり、endOfFrame.thenはFutureベースの非同期処理との統合に適しています。どちらを選ぶかは、コードの構造や好みに応じて決めるとよいでしょう。

---
## **iosアプリのライフサイクルイベントの確認方法**
[参照サンプルコード](https://github.com/Zheng-yuhao/yumemi_flutter_tranning_project/blob/main/lib/session_1/weather_screen.dart#L23)

stateを`WidgetsBindingObserver`継承することで、`didChangeAppLifecycleState()`をoverrideすることができるので、この中で今の`AppLifecycleState`の確認ができます。

---
## **エラー**

```
Launching lib/main.dart on iPhone 16 in debug mode...
Xcode build done.                                            4.0s
Failed to build iOS app
Error (Xcode): Invalid depfile: /Users/zheng.yuhao/pj_folder/yumemi_flutter_tranning_project/.dart_tool/flutter_build/1196bb05c7ffb7e8e334008ecadceb24/kernel_snapshot_program.d

Could not build the application for the simulator.
Error launching application on iPhone 16.

Exited (1).
```


基本は以下の方法で解決できます。
```
flutter clean
flutter pub get
flutter doctor -v
```