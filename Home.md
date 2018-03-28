# APIリファレンス

# class L6470
主要制御クラス。内部でArduono標準SPIモジュールを使用しています。
以下のメソッドを持ちます。

## 抽象化メソッド
### [L6470(byte _cs)]()
コンストラクタ。チップセレクト(CS)ピンの指定をここで行います。ほかシールドなどと被らないように確認してください。なお、CSピンの出力設定もこの関数内部で行います。

### [void Begin(void)]()
初期化処理。SPI.begin()をおこない、デバイスの初期化([ReserDevice()]())を行い、busyフラグがNonActiveになるまでループします。正常に終了した場合（現状必ず）L6470_OKを返します。

### [bool isBusy()]()
busyフラグ確認。アクティブの場合true（デバイスはActiveLowになってますが、trueが帰ります）。

## IC制御メソッド
## コマンド
詳しいコマンド詳細はデータシートを見ること
### [void Nop(void)]()
No Operation。なんのためにあるんだこれ。
### [void Run(byte dir,unsigned long spd)]()
Runコマンド。
* dir:方向指示
* spd:速度（20bit)
