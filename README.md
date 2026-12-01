# PS3 修理・解析データベース (PS3 Syscon Lookup & UART Tool)

PlayStation 3（PS3）の Syscon エラーコード検索、ファンテーブル計算、Syscon UART 接続・リアルタイム監視（PC Web Serial / Android WebUSB）、CSV ログビューワーを備えた静的 Web アプリ（PWA 対応）です。

## 主な機能

- **Syscon エラーコード検索**: エラーコードや部品名による絞り込み検索（`errors.json`）
- **PS3 Dev Wiki 日本語版**: Syscon・基板リビジョン等の技術資料リファレンス（`wiki.json`）
- **ファン速度 16進数 ⇔ % 計算機**: Syscon ファン制御テーブル用の変換ツール
- **Syscon UART 接続・リアルタイム監視**:
  - PC（Google Chrome / Microsoft Edge の Web Serial API）および Android + USB-OTG（Chrome の WebUSB API）対応
  - CXR / CXRF / SW（Sherwood）接続、温度・Duty リアルタイムグラフ、ファンテーブル編集、電圧変更、`lasterrlog` / `errlog` / `eepcsum` / `becount`
- **CSV ログビューワー**: 取得した監視 CSV のズーム・パン・PNG 出力

## Syscon AUTH 認証鍵の取り扱いについて（重要）

権利・ライセンス保護のため、**本リポジトリおよび Web サイトには Sony Syscon の AUTH 認証鍵データは一切同梱していません。**

UART ページを初めて開いた際（または「スクリプト等から鍵を読み込む」ボタンから）、利用者各自で用意した外部スクリプト（`ps3_syscon_uart_script.py` 等）を読み込むことで鍵データを抽出し、**お使いのブラウザ内（`localStorage`）にのみ保存**して認証を行います（外部サーバーへの送信は行いません）。

## ライセンスと適用範囲 (License)

本リポジトリのベースライセンスは **[MIT License](LICENSE)** ですが、コンテンツの出所に応じて以下の通り適用範囲を区分しています。

1. **ソースコード・ツール本体（HTML / CSS / JavaScript）**: **[MIT License](LICENSE)**
   - Web アプリケーションのプログラムおよび独自執筆の UI・解説テキストに適用されます（無保証・免責）。
2. **Dev Wiki 日本語版コンテンツ（`wiki.json` 等）**: **GNU Free Documentation License 1.2 (GFDL 1.2)**
   - [PS3 Developer Wiki](https://www.psdevwiki.com/ps3/) のドキュメントをもとに翻訳・整理した部分には、元の規約に従い **GFDL 1.2** が適用されます（[GFDL 1.2 原文](https://www.gnu.org/licenses/old-licenses/fdl-1.2.html)）。
3. **UART 通信プロトコル仕様の参照について**:
   - Syscon UART のコマンド体系（CXR / CXRF / SW）および AUTH シーケンスの仕様把握にあたり、PS3 Developer Wiki およびコミュニティ公開情報（[db260179/ps3syscon](https://github.com/db260179/ps3syscon) 等）を参考に JavaScript で独自実装しています（外部スクリプト本体・認証鍵は含みません）。

## 免責事項

- Syscon への EEPROM 書き込みや電圧変更、起動コマンドの誤操作は、PS3 本体の故障や起動不能（ブリック）につながる恐れがあります。作業はすべて自己責任で行ってください。
- 「PlayStation」「PS3」「CELL」「RSX」等はソニー・インタラクティブエンタテインメントまたは各権利者の商標・登録商標です。本プロジェクトは個人の技術研究・情報共有を目的とした非公式ツールであり、メーカー各社とは関係ありません。
