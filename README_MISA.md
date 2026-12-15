# RFID レコードプレイヤー 制作・メンテナンス記録

Raspberry Pi Zero WH と Spotify Connect（iPhone + AirPlay `自宅の AirPlay スピーカー`）を連携させた、子ども向け RFID レコードプレイヤーのカスタム構成・運用ドキュメントです。

---

## 1. ハードウェア構成・GPIO 配線メモ

* **本体:** Raspberry Pi Zero WH
* **電源供給:**
  * Raspberry Pi Zero WH: USB 5V 電源
  * ステッピングモーター（ULN2003）: Raspberry Pi 本体の 5V ピンから直接供給（※省スペース優先。容量不足やノイズ対策のため 2.5A〜3A 以上の電源推奨）
* **ピン接続一覧:**
  * **ホールセンサー（トーンアーム磁石検知）:** `GPIO 17`（プルアップ有効）
  * **ステッピングモーター（ULN2003 ドライバ）:** `GPIO 23, 18, 15, 14`（時計回り回転にするため標準配列 `[14, 15, 18, 23]` から逆順に変更済み）
  * **RFID リーダー（MFRC522）:** SPI 接続（標準ピン）

---

## 2. カスタマイズした独自機能（`record_player.py`）

1. **時計回り回転への反転**
   * `STEPPER_PINS = [23, 18, 15, 14]` に変更し、本物のレコードと同じ時計回りで回転。
2. **オートストップ機能（曲・プレイリスト終了時の自動停止）**
   * 再生開始から20秒経過後、5秒おきに Spotify の再生状態（`is_playing`）を確認。
   * **3回連続（約15秒間）** 停止状態が続いた場合に再生完了とみなし、モーターを自動停止（曲間の無音や一瞬の通信途切れによる誤停止を防止）。
   * 自動停止後は `auto_stopped = True` フラグにより、トーンアーム（磁石）を一度持ち上げて乗せ直すまでリピート再生せず待機。
3. **30分連続回転の安全タイマー**
   * 連続回転が **30分（1800秒）** に達した場合、モーター過熱防止のため自動でモーター停止＆Spotify一時停止を実行。
4. **iPhone スリープ時の Pushcut 通知＆ショートカット自動リレー**
   * 再生時に `NO_ACTIVE_DEVICE (404)` が返った場合、iPhone の **Pushcut Webhook URL** へ通知を送信。
   * 通知送信後、`5秒・8秒・12秒` の間隔で最大3回再生コマンドを自動リトライし、iPhone を優先ターゲットとして再生を開始。
5. **レジュームキャッシュ無効化**
   * ロック復帰後の再生エラー防止のため `playback_cache` を無効化し、常に最初から確実に再生。

---

## 3. iPhone 側ショートカット構成（「レコード準備」）

Pushcut の通知タップ時に実行される iOS ショートカットのアクション順：
1. **再生出力先を設定** → `自宅の AirPlay スピーカー`
2. **Appを開く** → `Spotify`
3. **待機** → `2秒`
4. **音量を設定** → `0%`（前回の曲の音漏れ防止）
5. **再生/一時停止** → `再生`（Spotify をアクティブデバイス化）
6. **待機** → `3秒`
7. **音量を設定** → `50%`（ラズパイ側のリトライで切り替わったレコード曲の再生開始）

---

## 4. 日常の運用・メンテナンス手順

### A. 新しい RFID タグ（レコード）の追加・変更
※保護モード（Overlay File System）が有効な場合は、先に「手順C」で解除してから行います。

```bash
sudo systemctl stop record-player.service
cd ~/RFID-Record-Player
~/RFID-Record-Player/venv/bin/python3 install/setup.py
```
* メニューから登録後、以下のコマンドでプレイヤーを再開します：
```bash
sudo systemctl start record-player.service
```
* **「お気に入りの曲」を直接登録する場合の URI:** `spotify:user:YOUR_USER_ID:collection`
* **後からスマホだけで曲を入れ替えたい場合:** 空のプレイリストを作ってタグに紐づけておき、スマホの Spotify アプリ側でプレイリストの中身を編集する。

### B. スイッチ付き電源コード用の SD カード保護モード（Overlay File System）
お子様がスイッチで突然電源を切っても SD カードが破損しないよう、読み取り専用モードにします。

1. `sudo raspi-config` を実行
2. `4 Performance Options` → `P2 Overlay File System` を選択
3. オーバーレイ有効化：`<Yes>`（解除時は `<No>`）
4. ブートパーティション書き込み保護：`<Yes>`（解除時は `<No>`）
5. `<Finish>` で再起動

### C. サービス管理・ログ確認コマンド
* **状態確認:** `sudo systemctl status record-player.service`
* **再起動:** `sudo systemctl restart record-player.service`
* **直近ログ確認:** `sudo journalctl -u record-player.service -n 20 --no-pager`

---

## 5. GitHub バックアップ時の注意（秘密情報）

以下のファイル・情報は `.gitignore` で除外し、GitHub にはアップロードしないこと：
* `.env`（`SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, `SPOTIFY_REFRESH_TOKEN`, `PUSHCUT_URL`）
* `rfid.json`（個人用タグID・プレイリスト紐づけを残す場合はプライベートリポジトリ推奨）

---

## 6. レコード盤ラベル（シール）の作り方

子どもがどのレコードにどの曲が入っているか一目で選べるよう、レコード表面のラベルシールを自作。
* **デザイン作成:** Canva（円形レイアウトでアルバムジャケットやイラストを配置）
* **印刷:** Canon iNSPiC（ミニフォトプリンター用シール紙）で印刷してレコード盤に貼付
