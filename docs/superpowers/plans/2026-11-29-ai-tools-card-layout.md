# AI 工具卡片布局 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 手机设置 AI 工具详情去掉重复标题，并把客户端在线状态放到工具名后面。

**Architecture:** 只改 `Settings.tsx` 工具卡片 JSX 结构与 `styles.css` 中 `.tool-text` 相关样式；限额块与一行一卡已存在，不改动。

**Tech Stack:** React + 现有 `client/src` CSS。

## Global Constraints

- 不改限额数据源与连通性检测区块。
- 桌面端对话框与手机端共用同一套卡片结构（在线状态跟名称）。
- 说明文案（如「Claude 桌面客户端」）仍在名称下方。

## File Structure

- Modify: `client/src/Settings.tsx` — 去掉正文 h3；在线状态移入名称行。
- Modify: `client/src/styles.css` — `.tool-text-name` 横排；保证 `.link-state` 颜色不被 `.tool-text span` 盖掉。

---

### Task 1: 卡片结构与样式

**Files:**
- Modify: `client/src/Settings.tsx`（`tools` 区块）
- Modify: `client/src/styles.css`（`.tool-text` / `.tool-card` 附近）

**Interfaces:**
- Consumes: 现有 `prefs`、`notes`、`toolName`、`page`、`quotas`
- Produces: 无新 API

- [x] **Step 1: 改 Settings.tsx 卡片结构**

去掉 `setting-label` 整块；把 `link-state` 放进名称行：

```tsx
const tools = (
  <>
    <div className="setting is-stacked">
      <ul className="tool-cards">
        {ALL_TOOLS.map((tool) => {
          // ... existing shown/running/quota locals unchanged ...
          return (
            <li key={tool} className={shown ? "tool-card is-shown" : "tool-card"}>
              <div className="tool-card-head">
                <div className="tool-text">
                  <div className="tool-text-name">
                    <strong>{toolName[tool]}</strong>
                    {prefs ? (
                      <span className={running ? "link-state on" : "link-state"}>
                        <span className="dot" />
                        {running ? tr("客户端已开启", "App is open") : tr("客户端未开启", "App is not open")}
                      </span>
                    ) : (
                      <span className="link-state">
                        <Spinner />
                        {tr("检测中", "Checking")}
                      </span>
                    )}
                  </div>
                  <span>{notes[tool]}</span>
                </div>
                {/* switch unchanged */}
              </div>
              {page && (
                <div className="tool-card-quota">
                  {/* unchanged */}
                </div>
              )}
            </li>
          );
        })}
      </ul>
    </div>
    {/* 连通性检测 unchanged */}
  </>
);
```

- [x] **Step 2: 改 styles.css**

在 `.tool-text` 规则旁增加：

```css
.tool-text-name {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  min-width: 0;
}
.tool-text .link-state { color: var(--muted); }
.tool-text .link-state.on { color: var(--signal); }
```

（避免 `.tool-text span { color: var(--faint) }` 盖掉在线态绿色。）

- [x] **Step 3: 目视验收**

手机设置 → AI 工具：只剩顶栏一个「AI 工具」标题；名称后跟圆点状态；限额行仍在；一行一张卡。

- [x] **Step 4: Commit**

```bash
git add client/src/Settings.tsx client/src/styles.css
git commit -m "Put tool online status beside the name and drop the duplicate AI tools heading."
```

