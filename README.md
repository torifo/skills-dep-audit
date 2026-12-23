[English](#english) | [日本語](#日本語)

---

## English

### skills-dep-audit

> Audits dependencies for vulnerabilities, outdated versions, and unused packages

A [Claude Code](https://claude.ai/code) skill that audits project dependencies and reports findings categorized by severity with clear upgrade or removal paths.

#### Install

```bash
git clone https://github.com/torifo/skills-dep-audit /tmp/skills-dep-audit
cp -r /tmp/skills-dep-audit/dep-audit ~/.claude/skills/
```

#### Usage

Use before releases, after CVE alerts, or during periodic security reviews.

**What it checks:**
- Security vulnerabilities (via `npm audit`, `pip-audit`, `go vuln`, etc.)
- Outdated versions with breaking changes
- Unused packages adding bundle weight

**Output format:**
```
CRITICAL (fix now):
  lodash@4.17.15 — prototype pollution (CVE-2021-23337)
  → npm install lodash@4.17.21

OUTDATED (review):
  react@17.0.2 → 19.0.0 (major, breaking changes)
```

#### Related Skills

- [skills-dead-code](https://github.com/torifo/skills-dead-code) — removes unused code that may pull in unused deps

---

## 日本語

### skills-dep-audit

> 脆弱性・古いバージョン・未使用パッケージを依存関係から検出する

[Claude Code](https://claude.ai/code) のスキル。プロジェクトの依存関係を監査し、深刻度別に分類した結果と明確なアップグレード・削除パスを報告します。

#### インストール

```bash
git clone https://github.com/torifo/skills-dep-audit /tmp/skills-dep-audit
cp -r /tmp/skills-dep-audit/dep-audit ~/.claude/skills/
```

#### 使い方

リリース前、CVEアラート後、定期セキュリティレビュー時に使います。

**チェック内容:**
- セキュリティ脆弱性（`npm audit`、`pip-audit`、`go vuln` など）
- 破壊的変更を含む古いバージョン
- バンドルサイズを増やす未使用パッケージ

#### 関連スキル

- [skills-dead-code](https://github.com/torifo/skills-dead-code) — 未使用の依存関係を引き込む未使用コードを削除する

---

## License / ライセンス

[MIT](LICENSE) © 2026 torifo
