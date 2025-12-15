# Snowflake 開発ガイドライン（社内標準）

> 版: v1.0 / 作成日: 2025-12-15 / 作成者: データチーム

このドキュメントは、Snowflake における安全・高品質な開発を実現するための社内標準です。開発フロー、命名規則、権限と環境分離、デプロイルール、ベストプラクティス、CI/CD 例を含みます。

---

## 目次
- [1. 方針](#1-方針)
- [2. 開発フロー](#2-開発フロー)
- [3. 命名規則](#3-命名規則)
- [4. 権限・環境分離](#4-権限環境分離)
- [5. デプロイルール](#5-デプロイルール)
- [6. ベストプラクティス](#6-ベストプラクティス)
- [7. ディレクトリ構成（Git）](#7-ディレクトリ構成git)
- [8. コードレビュー観点チェックリスト](#8-コードレビュー観点チェックリスト)
- [9. ログ記録テンプレート](#9-ログ記録テンプレート)
- [10. CI/CD サンプル（GitHub Actions）](#10-cicd-サンプルgithub-actions)
- [11. 禁止事項](#11-禁止事項)
- [12. 付録: よくある調整ポイント](#12-付録-よくある調整ポイント)

---

## 1. 方針
- **レビュー完了前に Snowflake へ登録しない**（オブジェクト作成・変更を行う SQL の実行を禁止）。
- **Git で全ての SQL を管理**し、Pull Request（PR）によるレビューを必須化。
- **環境分離（DEV → STG → PROD）** と **権限分離** により安全なデプロイを実施。
- **冪等性**（`CREATE OR REPLACE` / `IF NOT EXISTS`）を徹底。
- **監査可能なログ**（プロシージャ開始・終了・エラー）を残す。

## 2. 開発フロー
1. **SQL 作成（ローカル or Git）**
   - SQL をファイル化（例: `ddl/create_tables.sql`）。
   - **Snowflake へ直接実行しない**（レビュー完了まで）。
2. **コードレビュー（PR）**
   - レビュー観点は [8. チェックリスト](#8-コードレビュー観点チェックリスト) を参照。
3. **承認後デプロイ**
   - DEV → STG → PROD の順で反映。
   - 本番は**デプロイ専用ロール / CI/CD**が実行。
4. **監査とロールバック**
   - Query History / PROC_LOG で監査。
   - 変更は SQL を修正して再デプロイ（`CREATE OR REPLACE`）。

## 3. 命名規則
- **データベース**: `<PROJECT>_<ENV>`（例: `SALES_DEV`, `SALES_STG`, `SALES_PROD`）
- **スキーマ**: `STAGING`, `CORE`, `UTIL`, `MART` など用途に応じて固定。
- **テーブル**: `T_<業務領域>_<エンティティ>`（例: `T_SALES_ORDER`）
- **ビュー**: `V_<業務領域>_<概要>`（例: `V_SALES_ORDER_SUMMARY`）
- **プロシージャ**: `P_<処理名>`（例: `P_LOAD_ITEMS`）
- **タスク**: `TASK_<頻度>_<処理名>`（例: `TASK_DAILY_ETL`）
- **ファイルフォーマット**: `FF_<形式>_<用途>`（例: `FF_CSV_INBOUND`）
- **ステージ**: `STG_<ソース>_<用途>`（例: `STG_S3_INBOUND`）

## 4. 権限・環境分離
- **環境**
  - DEV（開発）：試行・単体テスト。開発者が CREATE 可。
  - STG（検証）：結合テスト・UAT。限定メンバーのみ。
  - PROD（本番）：本番運用。開発者は直接 CREATE 不可。
- **権限分離**
  - `DEV_ROLE`: DEV で DDL 可。
  - `DEPLOY_ROLE`: STG/PROD で CI/CD による DDL のみ可。
  - 最小権限原則（Least Privilege）。

## 5. デプロイルール
- **手動デプロイ（小規模）**
  - Snowsight で承認済み SQL を DEV/STG に実行。
- **自動デプロイ（推奨）**
  - GitHub Actions / Azure DevOps / Jenkins + `snowsql` or Terraform。
  - Secrets でアカウント情報管理。

## 6. ベストプラクティス
- Git で **全 SQL（DDL/PROC/TASK）を管理**。
- **冪等性**: `CREATE OR REPLACE`, `IF NOT EXISTS` を活用。
- **ログ**: プロシージャで開始・終了・エラーを記録（テーブル or 結果セット）。
- **監査**: Query History / Information Schema を活用。
- **テスト**: DEV でサンプルデータを用いた再現可能なテストケース。
- **パフォーマンス**: 必要に応じクラスタリングキー / 適切な FILE FORMAT 設定 / COPY の `ON_ERROR`。

## 7. ディレクトリ構成（Git）
```text
snowflake-project/
├── ddl/
│   ├── create_tables.sql
│   ├── create_views.sql
├── procedures/
│   ├── p_load_items.sql
│   ├── p_etl_daily.sql
├── tasks/
│   ├── create_tasks.sql
├── utils/
│   ├── file_formats.sql
│   ├── stages.sql
├── README.md
```

## 8. コードレビュー観点チェックリスト
- **命名規則**: 規約に準拠しているか。
- **セキュリティ**: ロール・権限は最小か。外部ステージの認証情報の扱い。
- **冪等性**: `CREATE OR REPLACE` / `IF NOT EXISTS` の利用。
- **エラー処理**: プロシージャの `EXCEPTION` ブロック・`ON_ERROR` 設定。
- **ログ記録**: 開始/終了/エラーの記録があるか。
- **パフォーマンス**: 不要なフルスキャン回避、クラスタリングキー検討。
- **依存関係**: 実行順序・前提となるステージ/フォーマット/テーブルの有無。

## 9. ログ記録テンプレート
### 9.1 ログテーブル
```sql
CREATE SCHEMA IF NOT EXISTS UTIL;
CREATE OR REPLACE TABLE UTIL.PROC_LOG (
  PROC_NAME     STRING,
  RUN_ID        STRING,
  STATUS        STRING,         -- START / END / ERROR
  MESSAGE       STRING,
  START_TS      TIMESTAMP_NTZ,
  END_TS        TIMESTAMP_NTZ,
  DURATION_MS   NUMBER,
  CONTEXT_JSON  VARIANT
);
```

### 9.2 プロシージャ（SQL 言語）
```sql
CREATE OR REPLACE PROCEDURE UTIL.P_EXAMPLE(
  P_TASK_NAME STRING,
  P_CONTEXT   VARIANT
)
RETURNS STRING
LANGUAGE SQL
AS
$$
DECLARE
  V_PROC_NAME STRING DEFAULT 'UTIL.P_EXAMPLE';
  V_RUN_ID    STRING DEFAULT UUID_STRING();
  V_START_TS  TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP();
BEGIN
  INSERT INTO UTIL.PROC_LOG (PROC_NAME, RUN_ID, STATUS, MESSAGE, START_TS, CONTEXT_JSON)
  VALUES (V_PROC_NAME, V_RUN_ID, 'START', COALESCE(P_TASK_NAME, '処理開始'), V_START_TS, P_CONTEXT);
  COMMIT;

  -- 本処理 ...

  INSERT INTO UTIL.PROC_LOG (PROC_NAME, RUN_ID, STATUS, MESSAGE, START_TS, END_TS, DURATION_MS, CONTEXT_JSON)
  VALUES (
    V_PROC_NAME, V_RUN_ID, 'END', '正常終了', V_START_TS, CURRENT_TIMESTAMP(),
    DATEDIFF('millisecond', V_START_TS, CURRENT_TIMESTAMP()), P_CONTEXT
  );
  COMMIT;

  RETURN 'OK: ' || V_RUN_ID;
EXCEPTION
  WHEN OTHER THEN
    INSERT INTO UTIL.PROC_LOG (PROC_NAME, RUN_ID, STATUS, MESSAGE, START_TS, END_TS, DURATION_MS, CONTEXT_JSON)
    VALUES (
      V_PROC_NAME, V_RUN_ID, 'ERROR', SQLERRM, V_START_TS, CURRENT_TIMESTAMP(),
      DATEDIFF('millisecond', V_START_TS, CURRENT_TIMESTAMP()),
      OBJECT_CONSTRUCT('context', P_CONTEXT, 'sqlstate', SQLSTATE, 'sqlcode', SQLCODE)
    );
    COMMIT;
    RETURN 'NG: ' || SQLERRM || ' (RUN_ID=' || V_RUN_ID || ')';
END;
$$;
```

## 10. CI/CD サンプル（GitHub Actions）
> 本番デプロイは自動化を推奨。Secrets で Snowflake 認証情報を安全に管理します。

```yaml
name: Deploy to Snowflake
on:
  push:
    branches: [ main ]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Install SnowSQL
        run: |
          sudo apt-get update && sudo apt-get install -y snowsql || true
      - name: Run DDL (PROD)
        env:
          SNOWSQL_ACCOUNT: ${{ secrets.SNOWFLAKE_ACCOUNT }}
          SNOWSQL_USER:    ${{ secrets.SNOWFLAKE_USER }}
          SNOWSQL_PWD:     ${{ secrets.SNOWFLAKE_PASSWORD }}
        run: |
          snowsql -a "$SNOWSQL_ACCOUNT" -u "$SNOWSQL_USER" -p "$SNOWSQL_PWD" \
                  -d SALES_PROD -s CORE -f ddl/create_tables.sql
```

## 11. 禁止事項
- レビュー完了前に **Snowflake に登録（CREATE/ALTER/DROP/GRANT 実行）** しない。
- 本番環境で **個人ロール**により直接 SQL を実行しない。
- 認証情報（キー・パスワード）を **リポジトリへ平文でコミットしない**。

## 12. 付録: よくある調整ポイント
- COPY INTO の `ON_ERROR` を要件に合わせて `CONTINUE` / `ABORT_STATEMENT` を選択。
- 同一ファイルの再取り込みが必要なら `FORCE = TRUE`。
- CSV 列型の明示キャスト（`$1::NUMBER`, `$4::TIMESTAMP_NTZ` など）。
- クラスタリングキーはアクセスパターンに合わせて設定（大規模テーブル）。

---

### 変更履歴
- v1.0 (2025-12-15): 初版作成。
