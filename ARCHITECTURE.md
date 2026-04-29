# ARCHITECTURE

## 概要
このリポジトリは、Go 1.18+ の Generics を使った DI（Dependency Injection）ライブラリ `github.com/samber/do/v2` の本体です。  
中核となるコンテナ実装はリポジトリ直下の Go ファイル群にあり、周辺として以下を同居させています。

- Web ドキュメントサイト（Docusaurus）: `docs/`
- 利用例（サンプルアプリ）: `examples/`
- HTTP デバッグ UI のフレームワーク別アダプタ: `http/`
- 統合寄りのテスト: `tests/`

---

## トップレベル構成

### コア実装（ルート直下）
DI コンテナの機能は、ルート直下の `*.go` に集約されています。責務ごとにファイルが分かれています。

- コンテナ/スコープの基盤
  - `injector.go`: `Injector` インターフェースと `InjectorOpts`（Hook、ログ、ヘルスチェック設定）を定義
  - `root_scope.go`: ルートコンテナ `RootScope` と `New` / `NewWithOpts` のエントリポイント
  - `scope.go`: 子スコープ管理、サービス探索、階層構造の実装
  - `virtual_scope.go`: 呼び出しチェーン追跡用のラッパー（循環依存検知・DAG 連携）

- サービス登録・解決
  - `di.go`: `Provide*` / `Override*` など登録 API の入口
  - `invoke.go`: `Invoke*` 系の解決処理（型一致判定、循環依存検知、Hook 呼び出し）
  - `service.go`: サービス型（lazy/eager/transient/alias）と内部ラッパー共通インターフェース
  - `service_lazy.go` / `service_eager.go` / `service_transient.go` / `service_alias.go`: サービス種別ごとの具体実装

- ライフサイクル/可観測性
  - `di_lifecycle.go`: `Healthchecker` / `Shutdowner` 系インターフェースと公開 API
  - `di_explain.go`: 依存関係やサービス状態を説明する Explain API の出力整形
  - `dag.go`: 依存グラフ（DAG）管理
  - `errors.go`: 代表的なエラー定義と `ShutdownReport`
  - `stacktrace/`: サービス定義元・呼び出し箇所追跡のためのスタックトレース補助

- 補助ユーティリティ
  - `utils.go`: 汎用ヘルパー
  - `main_test.go` および多数の `*_test.go`: コア単体テスト群

### HTTP デバッグ UI 拡張
`http/` は、DI の可視化・デバッグ用 Web UI を提供するパッケージ群です。

- 共通処理
  - `http/index.go`: UI トップページ HTML 生成
  - `http/service.go`, `http/scope.go`, `http/utils.go`: サービス/スコープ表示用ロジック
- フレームワーク別アダプタ
  - `http/std/`, `http/gin/`, `http/fiber/`, `http/echo/`, `http/chi/`
  - 各ディレクトリに `controllers.go` と独立した `go.mod` があり、最小依存で統合可能

### examples/
`examples/` はユースケース別のサンプル集です。導入手順よりも「実装パターンの実例」に重心があります。

- 例: `simple/`, `nested-scope/`, `transient-services/`, `service-aliases/`, `eager-loading/`
- HTTP 連携例: `examples/http/{std,gin,fiber,echo,chi}`
- 実践例: `web-application/`, `event-driven/`, `package-system/` など

### tests/
`tests/` はコア API の境界条件を広く確認する統合寄りテスト群です。

- 代表: `circular_dependencies_test.go`, `concurrent_operations_test.go`, `dependency_resolution_test.go`
- `tests/fixtures/car.go`: テスト用補助型

### docs/
`docs/` は公開ドキュメントサイト（Docusaurus）です。

- サイト設定
  - `docs/docusaurus.config.ts`, `docs/sidebars.ts`, `docs/package.json`
- コンテンツ
  - `docs/docs/`: ガイド本体（getting-started、service-registration、troubleshooting 等）
- UI カスタマイズ
  - `docs/src/`, `docs/static/`

### CI / リリース関連
- `.github/workflows/`
  - `test.yml`: テスト実行
  - `lint.yml`: 静的解析
  - `security.yml`: セキュリティチェック
  - `release.yml`: リリース処理
  - `doc.yml`: ドキュメント関連

### ビルド・依存管理
- `go.mod`: ルートモジュール定義（`github.com/samber/do/v2`）
- `go.work`: ワークスペース定義
- `Makefile`: build/test/lint/bench/coverage/docs 起動コマンド

---

## 設計上の読み方（最短ルート）
初見でコードを追う場合は、次の順で読むと全体像を把握しやすいです。

1. `injector.go`（公開インターフェース）
2. `root_scope.go` / `scope.go`（コンテナと階層）
3. `di.go`（登録 API）
4. `invoke.go`（解決と依存追跡）
5. `service_*.go`（インスタンス化戦略）
6. `di_lifecycle.go` / `dag.go`（ヘルスチェックとシャットダウン順序）
7. `di_explain.go` と `http/`（可視化・デバッグ）

---

## まとめ
このリポジトリは「コア DI 実装（ルート） + 可視化拡張（`http/`） + 利用例（`examples/`） + ドキュメントサイト（`docs/`） + 統合テスト（`tests/`）」という構成です。  
中核ロジックはルート直下に集約され、周辺ディレクトリが利用・検証・説明を支える構造になっています。
