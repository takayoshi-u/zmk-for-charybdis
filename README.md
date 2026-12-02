# zmk-config for Charybdis (4x6)

Charybdis (4x6) 分割キーボード（トラックボール付き）用の ZMK ファームウェア設定リポジトリです。

## キーマップ

![Keymap Layout](docs/keymap_layout.png)

## 主な設定ファイル

| ファイル | 役割 |
| :--- | :--- |
| `config/charybdis.keymap` | キーマップ（Layer 0 / Layer 1）および Mod-Tap 設定 |
| `config/boards/shields/charybdis/charybdis_right.conf` | トラックボール解像度（`CONFIG_PMW3610_CPI`）・スクロール感度（`CONFIG_PMW3610_SCROLL_TICK`） |
| `config/boards/shields/charybdis/charybdis_right.overlay` | スクロールモードを有効にするレイヤー（`scroll-layers`） |
| `config/charybdis.conf` | Bluetooth・ZMK Studio などの共通設定 |
| `build.yaml` | GitHub Actions のビルド対象（`charybdis_left` / `charybdis_right` / `settings_reset`） |

---

## キーボードの更新手順

### 1. 設定を変更して GitHub にプッシュ

設定ファイル編集後、任意のブランチへコミット＆プッシュすると GitHub Actions で自動ビルドが開始されます。

```bash
git add config/
git commit -m "Update keymap"
git push
```

> **補足（フォーク直後の初回のみ）**  
> フォークリポジトリで初めて Actions を実行する場合は、GitHub の **Actions** タブを開き、**「I understand my workflows, go ahead and enable them」** をクリックしてワークフローを有効化してください。

### 2. ファームウェア（`.uf2`）をダウンロード

1. GitHub リポジトリの **Actions** タブを開く。
2. 最新のビルドが完了（緑チェック）したら開き、下部の **Artifacts** から `firmware` をダウンロードして解凍する。
3. 解凍されたファイルを確認する：
   * `charybdis_right-nice_nano_v2-zmk.uf2`：右手側（親機／プライマリ）用
   * `charybdis_left-nice_nano_v2-zmk.uf2`：左手側（子機／セカンダリ）用
   * `settings_reset-nice_nano_v2-zmk.uf2`：設定初期化用（通常は不要）

### 3. キーボードへ書き込み

1. **右手側（親機）** を USB Type-C ケーブルで PC に接続する。
2. 本体の**リセットボタンを素早く2回押す**。
   * ブートローダーモードに入り、PC 上に `NICENANO` という USB ドライブがマウントされます。
3. `charybdis_right-nice_nano_v2-zmk.uf2` を `NICENANO` ドライブにドラッグ＆ドロップする。
   * 書き込み完了後、キーボードが自動で再起動してドライブが消えます（コピー完了時に OS 側で「ドライブが予期せず取り外されました」などの通知が出ても正常です）。
4. 左手側にも変更がある場合は、同様に左手側を接続し `charybdis_left-nice_nano_v2-zmk.uf2` を書き込む。
   * ※キーマップおよびトラックボール設定の変更のみであれば、右手側（親機）のみの書き込みで反映されます。

---

## トラブルシューティング

* **新しいキーマップが反映されない（ZMK Studio 使用歴がある場合）**  
  ZMK Studio で変更したキーマップは内部フラッシュに保存され、`charybdis.keymap` より優先されます。ZMK Studio（`zmk.studio`）上で **Restore Stock Settings** を実行するか、`settings_reset-nice_nano_v2-zmk.uf2` を一度書き込んでから再度ファームウェアを書き込んでください。
* **左右の接続や Bluetooth が不安定になった場合**  
  左右両方に `settings_reset-nice_nano_v2-zmk.uf2` を一度書き込んだあと、改めて左右それぞれのファームウェアを書き込んでください。
