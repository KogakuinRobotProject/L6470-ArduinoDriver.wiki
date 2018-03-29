# byte L6470::begin(void)

戻り値
　正常に終了した場合、L6470_OKが返されます。

初期化並びにモジュール動作開始。デバイスリセット([ResetDevice(void)](./void-ResetDecice(void)))をおこない、busyフラグを確認します。