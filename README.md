# Claude Code Skills Repo

這個 repo 是一個 **Claude Code skills 專用倉庫**，只放 `.claude/skills/` 底下的 skill，方便集中維護、版本控管，並複製到其他專案使用。

## 內含 Skill

### `ui-style` — UI 設計風格樣板庫

57 種可重複取用的網頁 UI 設計風格，每種都附結構化設計規格（字型、配色、招牌技法、程式片段、Do/Don't）與可直接開啟的 HTML 參考實作。做網頁時挑一個既有風格、套用其規格，即可產出風格一致的頁面。

- Skill 本體與說明：[.claude/skills/ui-style/](.claude/skills/ui-style/)
- 安裝與使用方式：見 [.claude/skills/ui-style/README.md](.claude/skills/ui-style/README.md)
- 風格速查表：[.claude/skills/ui-style/references/INDEX.md](.claude/skills/ui-style/references/INDEX.md)
- 風格畫廊（可直接 open）：[.claude/skills/ui-style/index.html](.claude/skills/ui-style/index.html)

## 怎麼用

```bash
# 複製某個 skill 到目標專案（專案層級）
cp -R .claude/skills/ui-style /path/to/your-project/.claude/skills/

# 或安裝到使用者層級（所有專案皆可用）
cp -R .claude/skills/ui-style ~/.claude/skills/
```

安裝後，在目標專案直接對 Claude 說需求即可（例如「用 Glassmorphism 做個登入頁」），Claude 會自動挑風格 → 讀規格 → 產出單檔 HTML。

> 路徑必須是 `.claude/skills/`（複數），Claude Code 才會自動辨識並載入 skill。

## 結構

```
.
└── .claude/
    └── skills/
        └── ui-style/         # 57 種 UI 風格樣板庫 skill
            ├── SKILL.md
            ├── README.md
            ├── index.html
            ├── references/
            └── examples/
```
