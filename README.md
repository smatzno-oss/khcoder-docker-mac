# KH Coder 3 Docker for macOS (Apple Silicon / Intel)

KH Coder 3 を macOS（Docker）環境で安定して動作させるための実行環境・修正パッチ一式です。

## 主な修正・拡張内容

1. **MeCab による名詞句・複合語抽出の修正**:
   - `menu.pm` および `mysql_nounphrases.pm` をパッチ修正し、MeCab 環境下で「TermExtractを利用（複合語抽出）」がエラーなく正常に動作するように改善。
2. **ダイアログ表示・文字化け修正**:
   - 前処理実行時の `missing: run_prep_dialog` 未定義キーエラーおよび、Tk/Perl 間での UTF-8 文字化けを `Encode::decode_utf8` による適切なエンコード処理で解消。
3. **データ読み込みの最適化**:
   - Excel 読み込みの環境依存エラーを回避し、UTF-8 CSV からのテキスト列自動認識および外部変数の安定読み込みに対応。
4. **起動スクリプトの集約**:
   - XQuartz の設定やコンテナ起動を一括で行う `khcoder.sh` を整備。

---

## 必要要件

- macOS（Apple Silicon / Intel 双方対応）
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [XQuartz](https://www.xquartz.org/)（GUI 表示用）

---

## 初期セットアップ

### 1. XQuartz の設定
1. XQuartz を起動し、「設定」→「セキュリティ」を開きます。
2. **「ネットワーク・クライアントからの接続を許可」にチェック** を入れます。
3. XQuartz を一度完全に終了（Cmd + Q）して再起動します。

### 2. リポジトリのクローン（サブモジュール含む）
```bash
git clone --recursive https://github.com/smatzno-oss/khcoder-docker-mac.git
cd khcoder-docker-mac
```
---

## カスタム辞書（NEologd + 医療用ユーザー辞書）の組み込み

本環境の MeCab には、システム辞書として **`mecab-ipadic-neologd`** を、ユーザー辞書（`userdic`）として以下の **医療用カスタム辞書3種** を組み込んでいます。

* **組み込み済み辞書一覧**
  * **システム辞書 (`dicdir`):** `mecab-ipadic-neologd`（新語・固有名詞対応）
  * **ユーザー辞書 (`userdic`):**
    * `comejisyo_kh.dic`（ComeJisyo / 医学用語辞書）
    * `hyakuyaku_kh.dic`（百薬辞書 / 医薬品名辞書）
    * `manbyo_kh.dic`（万病辞書 / 病名・症状辞書）

### 3. ファイル構成と配置先

ホスト側（Mac）のボリュームマウントによる上書きを防ぐため、辞書ファイルはイメージ内の `/usr/local/share/mecab/dic/medicaldics/` に配置しています。

* **リポジトリ内の配置:** `Docker/nl2e/medicaldics/` 配下に上記3つの `.dic` ファイルを格納
* **コンテナ内の配置:** `/usr/local/share/mecab/dic/medicaldics/`
* **MeCab設定ファイル (`/etc/mecabrc`):**
  ```ini
  dicdir = /usr/lib/x86_64-linux-gnu/mecab/dic/mecab-ipadic-neologd
  userdic = /usr/local/share/mecab/dic/medicaldics/comejisyo_kh.dic,/usr/local/share/mecab/dic/medicaldics/hyakuyaku_kh.dic,/usr/local/share/mecab/dic/medicaldics/manbyo_kh.dic
```