# ascendly-legal

Ascendlyアプリの利用規約・プライバシーポリシーを公開するための静的サイトリポジトリ。GitHub Pagesでホスティングし、アプリ更新を伴わずに改定可能な公開基盤として運用する。

## 公開URL

| 種別 | URL |
|---|---|
| トップページ | https://cat1sobe.github.io/ascendly-legal/ |
| プライバシーポリシー | https://cat1sobe.github.io/ascendly-legal/privacy/ |
| 利用規約 | https://cat1sobe.github.io/ascendly-legal/terms/ |
| バージョン情報（アプリ参照用） | https://cat1sobe.github.io/ascendly-legal/version.json |

## ディレクトリ構成

```
ascendly-legal/
├── index.html              # トップページ（規約・ポリシーへの導線）
├── privacy/
│   └── index.html          # プライバシーポリシー本文（公開HTML）
├── terms/
│   └── index.html          # 利用規約本文（公開HTML）
├── version.json            # アプリ参照用のバージョン情報
├── src/                    # 【マスター原本】
│   ├── privacy_policy.md   # プライバシーポリシー Markdownマスター原本
│   └── terms_of_service.md # 利用規約 Markdownマスター原本
└── README.md
```

- **マスター原本は本リポジトリの `src/` 配下** に存在する。アプリ本体リポジトリ（`new-Ascendly`）には規約本文の写しを置かない。
- 規約改定は本リポジトリで完結する。アプリ本体リポジトリには運用設計書（`document/common_design/legal_documents_operation.md`）のみを保持する。

## version.json 仕様

```json
{
  "terms": {
    "version": 1,
    "effective_date": "2026-05-22",
    "url": "https://cat1sobe.github.io/ascendly-legal/terms/"
  },
  "privacy": {
    "version": 1,
    "effective_date": "2026-05-22",
    "url": "https://cat1sobe.github.io/ascendly-legal/privacy/"
  }
}
```

| フィールド | 型 | 説明 |
|---|---|---|
| `terms.version` / `privacy.version` | integer | 単調増加（1, 2, 3...）。本改定時にインクリメント |
| `terms.effective_date` / `privacy.effective_date` | string (ISO 8601 / YYYY-MM-DD) | 施行日 |
| `terms.url` / `privacy.url` | string (URL) | 公開HTMLへの直リンク |

アプリは起動時に本JSONを取得し、端末側に保存された同意済みバージョンと比較する。version値が増えていた場合に再同意フローを発火させる。

## 規約改定時の作業フロー

1. **マスター原本を更新**: 本リポジトリの `src/privacy_policy.md` または `src/terms_of_service.md` を編集
2. **HTML更新**: `privacy/index.html` または `terms/index.html` の該当箇所を編集（手動変換）
3. **施行日表記の更新**: HTMLのメタ情報・フッターの「最終更新日」「施行日」を更新
4. **`version.json` を更新**:
   - 本改定の場合: 該当キーの `version` をインクリメント、`effective_date` を新施行日に更新
   - 軽微な修正の場合: バージョン・施行日は変更しない（再同意ダイアログは発火させない）
5. **コミット・プッシュ**: `git add . && git commit -m "..." && git push origin main`
6. **GitHub Pages 反映確認**: 通常1〜2分でビルドされる。Settings > Pages もしくは Actions タブでビルド状況を確認
7. **公開URLで表示確認**: 公開URLを開き、変更が反映されていることを確認

## 軽微な修正と本改定の判定基準

| 種別 | バージョン更新 | effective_date更新 | 再同意 |
|---|---|---|---|
| 誤字脱字の修正 | しない | しない | 不要 |
| 表現の調整（意味が変わらない範囲） | しない | しない | 不要 |
| 取得する情報の追加・削除 | する | する | 必要 |
| 利用目的の追加・変更 | する | する | 必要 |
| 第三者提供先の追加・変更 | する | する | 必要 |
| 連絡先・事業者情報の変更 | しない | しない | 不要 |

判断に迷う場合は本改定として扱い、バージョンを更新する（ユーザーに不利益のない範囲で慎重側に倒す）。

## マスター原本と公開HTMLの関係

- **マスター原本**: 本リポジトリの `src/*.md`
- **公開HTML**: 本リポジトリの `privacy/index.html` および `terms/index.html`
- アプリ本体リポジトリ（`new-Ascendly`）には規約本文の写しを置かない。
- マスターMarkdownと公開HTMLの同期は手動運用。
- 詳細な運用設計はアプリ本体リポジトリの `document/common_design/legal_documents_operation.md` を参照。

## ローカルでの表示確認

外部依存がないため、ローカルで簡易HTTPサーバを立てて確認できる。

```bash
# Python が入っていれば
cd /Users/shinya/mindfulness/ascendly-legal
python3 -m http.server 8000
# その後ブラウザで http://localhost:8000/ を開く
```

## トラブルシューティング

- **GitHub Pagesに反映されない**: Settings > Pages の Source 設定が `main` ブランチ・`/` ルートになっているか確認。Actions タブでビルドエラーが出ていないか確認
- **version.jsonの Content-Type が違う**: GitHub Pagesは拡張子から自動判定するため `.json` 拡張子であれば `application/json` で配信される
- **HTTPS鍵マークが警告状態**: GitHub PagesのHTTPS強制設定（Settings > Pages > Enforce HTTPS）が有効か確認

## 関連ドキュメント（アプリ本体リポジトリ）

- PRD: `document/10_legal_hosting/PRD.md`
- 運用設計書: `document/common_design/legal_documents_operation.md`
- 取得個人データ棚卸し: `document/common_design/personal_data_inventory.md`
