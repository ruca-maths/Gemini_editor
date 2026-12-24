# 校閲プロジェクト設定（.gemini/review_config.md）

- **対象リポジトリ:** `ruca-maths/<repo-name>`
- **ベースブランチ:** `main`
- **作業ブランチ:** `auto-review/pipeline`
- **専門分野:** 現代数学（例：公理的集合論 / 代数幾何 / 位相幾何 / 関数解析）
- **プリアンブル:** `preamble.tex`（なければ `main.tex` のプリアンブル部）
- **記法規約・設計資料:** `<Google Drive パス または リポジトリ内パス / なしの場合は「プリアンブルと既存本文に準拠」>`
- **参考文献フォルダ:** `<Google Drive パス または なし>`
- **文献ファイル:** `refs.bib`（なければ「なし」）
- **使用可能な定理・独自環境:** `theorem`, `lemma`, `proposition`, `corollary`, `definition`, `axiom`, `example`, `counterexample`, `remark`, `proof`, `solution`
- **厳密性・注記マクロ:** なし（独自マクロがある場合はここに記載）
- **読み込み禁止ファイル:** `combined_*.tex`, `*_all.tex`
- **GitHub Issue 連携:** `ON`（不要な場合は `OFF`）
